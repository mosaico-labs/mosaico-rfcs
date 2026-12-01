# LeRobot Datasets in the Watchdog

## Summary

This RFC lets the Watchdog of the Python SDK ingest LeRobot datasets, as it
already does for MCAP files and ROS bags. Today the Watchdog only looks at
files, while a LeRobot dataset is a folder, so a dataset copied into a
watched folder is never ingested ([#1291][issue]).

The Watchdog recognizes a dataset by the layout of its folder, and treats
the folder as a whole, without looking at the files inside it. It ingests
the dataset with the existing `LeRobotInjector`, which already creates one
sequence per episode.

Two parts of the design differ from files:

- **A dataset is ingested only when it is complete.** While LeRobot records
  a dataset, its Parquet files cannot be read, and a recording pauses for
  60 seconds between two episodes by default. So the age of the files is
  not enough: the Watchdog also checks that the files of the dataset are
  closed and that its metadata lists every episode.
- **The Watchdog records each episode, not each dataset.** An episode that
  fails is retried or quarantined on its own, without ingesting the others
  again. When a recording is resumed, the new episodes have no record yet,
  so they are ingested once the dataset is complete again.

The `LeRobotInjector` gets an option to ingest only some episodes of a
dataset. The Watchdog gets no new option.

## Glossary

- **Watchdog**: the module of the Python SDK (`mosaicolabs.watchdog`) that
  watches a folder and ingests the new files it finds, either once
  (`single-pass`) or until it is stopped (`daemon`).
- **Scan**: one pass of the Watchdog over the watched folder, to find what
  is new. In `daemon` mode a scan starts every few seconds.
- **State files**: two text files in the watched folder,
  `.already_loaded.txt` and `.quarantine_file.txt`, with one path per line.
  They record what the Watchdog has ingested and what failed, so that
  nothing is ingested twice. Removing a line from the quarantine file makes
  the Watchdog try that path again.
- **Quarantine**: where the Watchdog puts what failed to be ingested, so
  that it is not tried again at every scan.
- **LeRobot dataset**: a folder in the format of the
  [LeRobot][lerobot] library, version 3.0, with `meta/info.json`,
  `meta/episodes/` and `data/`. The SDK reads only this version.
- **Episode**: one recording of a task inside a LeRobot dataset, for
  example one attempt of a robot to pick an object. A dataset holds many
  episodes, numbered from 0. The LeRobot Bridge ingests each episode as its
  own sequence, named `<prefix>_episode_<index>`.
- **Parquet footer**: the end of a Parquet file, which describes its
  content. A Parquet file cannot be read without it, and a writer adds it
  only when it closes the file.
- **Finalize**: the last step of a LeRobot recording, which closes the open
  files and writes their footers.
- **Resume**: recording new episodes into an existing LeRobot dataset.

## Motivation

The Watchdog lets a team ingest its recordings without running an
injector by hand for each one: a robot or a workstation copies its
recordings into a folder, and the Watchdog ingests them. Today this works
for MCAP files and ROS bags, but not for LeRobot datasets, although the SDK
already has a LeRobot Bridge to ingest them.

The Watchdog lists only files with a supported extension (`.mcap`, `.bag`,
`.db3`). A LeRobot dataset is a folder of Parquet, JSON and, often, MP4
files, so the Watchdog ignores it. A team recording with LeRobot has to run
`mosaicolabs.lerobot_injector` by hand for each dataset, and again each
time it records new episodes into an existing one.

Supporting datasets is not only a matter of adding an extension, because a
dataset differs from a file in three ways:

- **It is written over a long time.** A recording with `lerobot-record`
  has 50 episodes by default, with 60 seconds between two episodes to reset
  the scene, when nothing is written. During the whole recording, the open
  Parquet files have no footer, so they cannot be read.
- **It is many sequences.** A failure usually concerns one episode, not the
  whole dataset.
- **It can grow.** A recording can be resumed later, to add episodes to the
  same dataset.

## Design

The changes are all in the Python SDK: the Watchdog
(`mosaicolabs.watchdog`) and the LeRobot Bridge
(`mosaicolabs.bridges.lerobot`). `mosaicod`, the protocol and the
ontologies do not change.

### Finding the datasets

During a scan, a folder is a dataset when `LeRobotLoader.is_dataset()` is
true for it, that is, when it has `meta/info.json`, `meta/episodes/` and
`data/`. The scan does not look inside a dataset, so its files are never
candidates on their own, and a dataset inside another dataset is ignored.

Some folders are never datasets:

- **The watched folder itself.** The state files are written inside it, and
  the Watchdog only ingests what is inside the watched folder.
- **Hidden folders**, whose name starts with `.`. The LeRobot Bridge writes
  an exported dataset into a hidden temporary folder, `.<name>.*`, and
  renames it once it is complete. Without this rule, a dataset exported
  into a watched folder could be ingested from the temporary folder, under
  a name that disappears right after.

`glob_pattern` is matched against the path of the dataset folder, as it is
against the path of a file. So a pattern like `"*.mcap"` keeps the current
behavior and ignores every dataset.

### When a dataset is complete

While LeRobot records a dataset, it keeps two Parquet files open: the data
file of the current episodes, in `data/`, and the metadata file of the
episodes, in `meta/episodes/`. Their footer is written only when they are
closed, either because they reached their maximum size or because the
recording is finalized. Until then, they cannot be read: the SDK fails to
open the dataset with `Parquet magic bytes not found in footer`.

Moreover, LeRobot writes `meta/info.json`, with the number of episodes,
after each episode, but it writes the metadata of the episodes only every
10 episodes. With the default settings, `meta/episodes/` itself appears
only after the first 10 episodes, or when the recording is finalized.

The age of the files is not enough to know that a recording is over:
between two episodes, `lerobot-record` waits 60 seconds by default, longer
than the 30 seconds of `--min-file-age`. With only the age, the Watchdog
would open the dataset during a pause, fail, and quarantine it.

So a dataset is complete when all these conditions hold:

1. No file of the dataset changed in the last `min_file_age_s` seconds, as
   for a file.
2. Every Parquet file in `meta/episodes/` has its footer.
3. The episodes in `meta/episodes/` are as many as `total_episodes` in
   `meta/info.json`.
4. Every data file that an episode points to exists and has its footer.

A dataset that is not complete is skipped and checked again at the next
scan, like a file that is too recent. Nothing is recorded for it.

These checks read only the footers of the Parquet files and the small
files in `meta/`, never the data. Moreover, they run only for a dataset
with episodes to ingest (see below): a dataset that is fully ingested costs
one read of `meta/info.json` per scan.

### Recording the episodes

The Watchdog records each episode in the state files, instead of the
dataset. An episode is written as the path of its dataset, then
`/episode_` and its index with 6 digits, like the sequence names, for
example `run_01/pusht/episode_000042` (see the
[Open Questions](#open-questions)). The state files keep one path per
line, so they can still be edited by hand, for example to retry a single
episode.

At each scan, the Watchdog compares `total_episodes` in `meta/info.json`
with the episodes of the dataset already recorded. If some episodes have no
record, and the dataset is complete, the dataset is queued with the list of
these episodes, which are marked as queued.

Recording episodes, instead of the dataset, answers three questions with
the same mechanism:

- **Partial failures.** Some episodes of a run can fail, while the others
  are ingested. Each one is recorded with its own result, so the episodes
  ingested are not ingested again, and the failed ones follow the error
  policy of the Watchdog.
- **Retries.** A retry ingests only the episodes that failed.
- **New episodes.** When a recording is resumed, LeRobot writes the new
  episodes into new data and metadata files, and does not change the files
  of the old episodes. The new episodes have no record, so they are
  ingested once the dataset is complete again.

### Ingesting the episodes

A queued dataset is ingested by one run of `LeRobotInjector`, with the
same settings as the other injectors of the Watchdog: no user metadata,
`on_error=Delete` (an episode that fails is not kept),
`topics_on_error=Raise`, and the connection and log settings of the
Watchdog.

The injector gets a new option, `episodes`, the list of the episodes to
ingest, like the `episodes` argument of `LeRobotDataset`. The Watchdog
passes the episodes that have no record. The default, `None`, ingests every
episode, as today.

After the run, the Watchdog needs to know the result of each episode. The
injector already exposes the episodes that failed (`failed_episodes`), and
it will also expose the episodes that were ingested. Both are available
even when the run is interrupted (`Ctrl-C`) or stops with an error, so the
Watchdog can record the episodes ingested before the interruption.

### Errors and retries

The error policy of the Watchdog, `on_error`, applies to each episode:

- `quarantine`: the episodes that failed are quarantined.
- `retry`: the episodes that failed are ingested again, in a new run with
  only them, up to `retry_number` times. Then they are quarantined.
- `raise`: the ingested episodes are recorded, then the Watchdog stops with
  the error. The failed episodes are not recorded, so they are tried again
  at the next start.

When a run stops before reaching some episodes, for example because the
connection to `mosaicod` is lost, these episodes count as failed.

A dataset that cannot be opened at all, for example because its version is
not 3.0 or its `meta/info.json` is malformed, has no episode to record. In
this case the path of the dataset itself is quarantined, and the Watchdog
ignores it until the line is removed from the quarantine file.

The injector creates the sequence of an episode before ingesting it, and
the creation fails if the sequence already exists. In this case the
existing sequence is not modified, and the episode fails with
`already exists`. I checked this on a local `mosaicod`: running the
injector twice on the same dataset leaves the sequences of the first run
as they were, with the same creation time, size and session.

### Sequence names

The prefix of the sequences is built from the path of the dataset folder,
with the same rules as the name of a file: the folders are joined with
`-`, and the characters a sequence name cannot hold become `_`. So the
episodes of `run_01/pusht` become `run_01-pusht_episode_000000`,
`run_01-pusht_episode_000001`, and so on.

These names never clash with the names of files, which always end with
`__<extension>`, such as `run_01-drive__mcap`.

### Configuration

The Watchdog gets no new option, in `WatchdogConfig` or in the CLI. The
visible change is in its behavior: a Watchdog running on a folder that
holds LeRobot datasets now ingests them, where today it ignores them. A
user who does not want this can set `glob_pattern`.

The documentation of the Watchdog describes the datasets, when they are
ingested, and how their episodes appear in the state files.

## Drawbacks

- **The behavior changes for existing users.** A Watchdog already running
  on a folder with LeRobot datasets starts ingesting them after the
  upgrade.
- **Camera data recorded as video is not ingested.** LeRobot records the
  cameras as video by default, and the LeRobot Bridge does not support
  video features yet: it skips them with a warning. With the Watchdog,
  nobody may read that warning.
- **The state files grow.** They get one line per episode, so a dataset of
  1,000 episodes adds 1,000 lines, which the Watchdog reads at every scan.
- **A dataset that never becomes complete is never ingested.** A recording
  that crashes before it is finalized leaves its files without a footer,
  and the Watchdog waits for it forever. It can only report this in its
  logs.
- **The episode index identifies an episode.** If a dataset is rewritten
  under the same path, with other episodes under the same indexes, the
  Watchdog considers them already ingested.
- **The LeRobot Bridge gets a new option** (`episodes`) and a new property
  (the episodes ingested), which it has to keep.

## Alternatives

- **Ingest a dataset once, as a whole.** The dataset path is recorded like
  a file, and the dataset is never checked again. It is simpler, but the
  new episodes of a resumed recording are never ingested, a retry ingests
  every episode again, and a run where only some episodes fail has no good
  result: recording it as ingested loses the failed episodes, and
  quarantining it hides the ingested ones.
- **Ask `mosaicod` which episodes exist.** Instead of recording the
  episodes, the Watchdog skips those whose sequence already exists. It
  needs no new lines in the state files, but a sequence with the same name
  may come from another source, and an episode that failed was deleted, so
  it would be tried again at every scan.
- **Use only the age of the files.** It fails with the default settings of
  `lerobot-record`, as explained in
  [When a dataset is complete](#when-a-dataset-is-complete).
- **A marker file.** The dataset is ingested only once a file such as
  `.ready` appears in it. It is reliable, but LeRobot does not write it, so
  every user would have to add this step.
- **A new option to enable datasets.** Datasets are ingested only with an
  option such as `--lerobot`. It avoids the change of behavior, but it adds
  an option for something the Watchdog can detect alone.

## Out of Scope

These questions are related to this RFC, but they depend on decisions
taken elsewhere, so they do not block its approval.

- **Video features.** Ingesting the cameras recorded as video is a change
  of the LeRobot Bridge, which the Watchdog will get without further
  changes.
- **Object stores.** The Watchdog does not read object stores yet
  (`ObjectStoreFileSource` is not implemented). Datasets in an object store
  are answered together with the files.
- **Datasets on the Hugging Face Hub.** The Watchdog reads only local
  folders.
- **Datasets rewritten under the same path.** Recognizing that an episode
  changed needs a way to identify its content, which LeRobot does not
  provide.
- **Settings for each dataset**, such as column filters or user metadata.
  The Watchdog has no such settings for files either.

## Open Questions

Each question is followed by a proposal, as a starting point for the
discussion.

- **Question:** Should the Watchdog ingest datasets by default, or only
  when an option enables them?
  - **Proposal:** by default, since ingesting what it can is the purpose
    of the Watchdog. `glob_pattern` can exclude them, and the CHANGELOG
    describes the change.
- **Question:** Should a dataset recorded with video be ingested without
  its camera data?
  - **Proposal:** yes, as the LeRobot Bridge does today, so that the other
    features are ingested. The documentation of the Watchdog explains it,
    and the Watchdog logs the skipped features of each dataset once.
- **Question:** How should an episode appear in the state files?
  - **Proposal:** the path of its dataset, then `/episode_` and its index
    with 6 digits, for example `run_01/pusht/episode_000042`, like the
    name of its sequence. It cannot clash with a file, since the Watchdog
    records only files with a supported extension.
- **Question:** What should happen to a dataset that cannot be opened at
  all?
  - **Proposal:** its path is quarantined, so it is not tried again at
    every scan, and removing the line tries it again, as for a file.
- **Question:** Should the `LeRobotInjector` ingest only some episodes of a
  dataset?
  - **Proposal:** yes, with an `episodes` option, like `LeRobotDataset`,
    and a property with the episodes ingested in the last run. Both are
    useful outside the Watchdog too, for example to ingest a few episodes
    of a large dataset by hand.

## Left to the Implementation

- **Question:** How should the scan check that a Parquet file has its
  footer?
  - **Proposal:** read the footer with `pyarrow.parquet.read_metadata()`,
    which reads only the end of the file, and also gives the number of
    episodes in `meta/episodes/`.
- **Question:** How should a candidate of the Watchdog describe a dataset
  and the episodes to ingest?
  - **Proposal:** `FileRef` keeps the path of the dataset, and gets the
    list of the episodes to ingest. Two candidates are the same when their
    path and their episodes are the same.
- **Question:** How should the Watchdog report a dataset that stays
  incomplete for a long time?
  - **Proposal:** a log line when a dataset is found incomplete, and again
    only when its state changes, so that a daemon does not repeat it at
    every scan.

## From RFC to Discussion

Once this RFC is approved, it is split into the parts below, as described
in [From an RFC to the code][rfc-to-code]. Each part becomes a discussion
in the [Issue category][discussions] of the Mosaico discussions.

Parts 1 and 2 are independent, and part 3 needs both.

### 1. Ingesting some episodes of a dataset

`LeRobotInjector` gets the `episodes` option and exposes the episodes
ingested in the last run, also after an interruption or an error.

- **Sections:** [Ingesting the episodes](#ingesting-the-episodes)
- **Modules:** `mosaicolabs.bridges.lerobot`
- **Open questions:** the `episodes` option of the `LeRobotInjector`

### 2. Finding the complete datasets

The scan finds the dataset folders, skips the hidden ones and the watched
folder, does not look inside them, and checks whether they are complete.

- **Sections:** [Finding the datasets](#finding-the-datasets),
  [When a dataset is complete](#when-a-dataset-is-complete)
- **Modules:** `mosaicolabs.watchdog` (`file_source.py`)
- **Left to the implementation:** checking the footers, reporting the
  incomplete datasets

### 3. Ingesting the datasets

The Watchdog records the episodes, queues the datasets with episodes to
ingest, ingests them with `LeRobotInjector`, and applies `on_error` to each
episode. The documentation of the Watchdog describes the datasets.

- **Sections:** [Recording the episodes](#recording-the-episodes),
  [Errors and retries](#errors-and-retries),
  [Sequence names](#sequence-names), [Configuration](#configuration)
- **Modules:** `mosaicolabs.watchdog` (`dispatcher.py`, `helpers.py`,
  `file_state_store.py`, `watchdog.py`), and the documentation
- **Open questions:** datasets by default, datasets with video, episodes in
  the state files, datasets that cannot be opened
- **Left to the implementation:** the candidate of a dataset

[issue]: https://github.com/mosaico-labs/mosaico/issues/1291
[lerobot]: https://github.com/huggingface/lerobot
[rfc-to-code]: https://github.com/mosaico-labs/mosaico-rfcs#from-an-rfc-to-the-code
[discussions]: https://github.com/mosaico-labs/mosaico/discussions/categories/issue
