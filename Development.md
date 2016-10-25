# AxoPy Development and Design Issues

This page is for describing design issues and corner cases as well as explaining some design decisions.

## Overview

AxoPy is intended to provide the following (organized by module/subpackage):

- `application`: User interface framework for building experiments consisting of units called “tasks”, based on Qt (PyQt5)
- `tasks`: Some common operations like viewing signals from a data source in real time, viewing recording files, processing recordings (e.g. computing features) and viewing the results
- `widgets`: Some common widgets to make building custom task UIs easy, like a progress bar prompting onset/offset of a gesture, image deck for prompting a response
- `daq`: Data acquisition interface, with a separate thread to make it interoperable with the UI
- `storage`: Data storage and retrieval interface based on hdf5 (h5py)
- `pipeline`:
    - Processing pipeline infrastructure to set up processing blocks and connect them in any (I think) feedforward configuration.
    - Some processing blocks for common operations like windowing, filtering, feature extraction, prediction (e.g. via scikit-learn estimators)
- `features`: Functions for computing common features for EMG control (and potentially others)

## Status

The `features`, `pipeline`, and `daq` APIs are pretty well defined and I’m happy with them for the most part.

The `widgets` subpackage is fairly sparse, but it’s not difficult to build on and isn’t really a design issue.

The `storage` module is something I’m currently wrestling with a bit, but it’s getting there.

The `application` (and `tasks` as a result) interface contains the most design decisions and I haven’t identified something I really like yet.

## Current Design Issues

### User Interface

The main interface is a `QMainWindow` that you install tasks into. Each task is derived from a `QWidget` and shows up as a tab in the main window. There are some tasks that are simple enough to be flexibly programmed and built in (e.g. an "oscilloscope" task that just reads in data from a data acquisition device and plots it in real time), but the researcher will inevitably have to implement some custom tasks. Providing a full-featured experiment building framework complete with tons of built-in experiment implementations is not a goal.

Currently, the top-level description of creating an experiment is:

1. Write your custom tasks.
2. Create an [`entry_point`](https://packaging.python.org/distributing/?highlight=entry_points#entry-points) to launch the experiment application.
3. Write the entry point (main function) which spins up the `QApplication` (AxoPy should make this convenient) and install custom and built-in tasks to the AxoPy main UI.

So let's expand on each of these.

#### Writing Tasks

This is where the design of AxoPy is crucial. If the interface for implementing custom tasks is poor, the whole thing falls apart. A task is underlyingly a `QWidget` that should implement the UI and handle the task workflow. Let's go through the types of tasks with an example. We would like to run an experiment where the tasks are:

1. We select a participant (or create one)
2. Let the participant view raw EMG signals
3. Record raw EMG while the participant produces a set of gestures
4. Browse the raw recordings to make sure nothing went wrong
5. Compute features from the raw recordings and save them, optionally visualizing the result
6. Use the features from task 5 to train a regression algorithm and use that to control a cursor in real time

Each of these tasks belong to one of the following task types (roughly in order of increasing complexity):

- `ParticipantSelectionTask`: Lists participants in storage and can create new ones. AxoPy will have this built in but it will be extensible so custom participant attributes can be saved. Example: task 1.
- `RealtimeVisualizationTask`: Reads data from a data acquisition device and displays it. May perform some computation on the data but cannot write the processed data. Example: task 2.
- `DataVisualizationTask`: Reads data from storage and displays it. May perform computation on the data but cannot write it to storage. Example: task 4.
- `ProcessingTask`: Similar to a `DataVisualizationTask`, but can write processed data to storage. Example: task 5.
- `ExperimentTask`: The most complex type of task, with the need to read data from a DAQ, read data from storage, generate and store new data, with some kind of visualization or stimulus for the participant. Example: tasks 3 and 6.

These then are the main properties tasks will have:

- **locking**: tasks that can’t be navigated away from once started. Examples include basically all tasks that collect data. Base UI should disable the tab bar until the task is paused or completed.
- **requires participant**: tasks that aren’t useful without having a participant selected. Examples include experiment tasks, experiment data visualization tasks, data processing tasks. You can activate the task’s tab, but the tab is disabled with a message saying it requires a participant to be selected.
- **requires data read access**: tasks that require a participant and data from a specific task for that participant. Examples include an experiment task that relies on data generated from another experiment task and/or processed data from another experiment task. You can activate this task’s tab, but the tab should be disabled with a message saying that it requires data.
- **requires data write access**: tasks that require the ability to write to data storage. Examples include experiment tasks, processing tasks. Data writing tasks are (I think) always going to also be locking, require a participant. Most will also require data read access.
- **requires DAQ**: tasks that need to access data from a data acquisition device. Examples include oscilloscope-type tasks and experiment tasks. Not necessarily locking.


#### Writing the Entry Point

The programming interface involves setting up the main UI and installing tasks into it (that the user instantiates). The main UI receives the data storage object and the data acquisition device object. It then wraps the data acquisition device in a QThread and gives its children (the tasks) access to that thread and some portion of the data storage. This entry point then serves essentially as a flexible configuration "script" where data acquisition parameters (e.g. sample rate, active channels, samples per update) and task parameters (number of trials, duration of trials) are set. I envision some experiments consisting almost solely of an entry point script, but this won't happen until AxoPy matures quite a bit and/or helper libraries are developed for common tasks that don't fit into AxoPy itself.


## Wouldn’t it be cool if...

- There was support for using a different user interface backend?
- The processing pipeline supported source and sink nodes so you could lift data from storage as a simulated data acquisition device and output data straight to storage?
