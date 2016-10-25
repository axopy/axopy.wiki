# AxoPy Development and Design Issues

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

The main interface is a QMainWindow that you install tasks into. Each task is derived from a QWidget and shows up as a tab in the main window. There are some tasks that are simple enough to be flexibly programmed and built in (e.g. an “oscilloscope” task that just reads in data from a data acquisition device and plots it in real time), but the researcher will inevitably have to implement some tasks themselves. I want to provide some standard widgets to make this as easy as possible for somewhat standard tasks, but some things you might want to do just can’t be foreseen. This means the researcher has to write some PyQt5 code. It’s not ideal, but I can’t think of a way around it without a ton of effort. It’s not really a goal of mine anyway.
Currently, the programming interface involves setting up the main UI and installing tasks into it (that the user instantiates). The main UI receives the data storage object and the data acquisition device object. It then wraps the data acquisition device in a QThread and gives its children (the tasks) access to that thread and some portion of the data storage.

## Wouldn’t it be cool if...

- There was support for using a different user interface backend?
- The processing pipeline supported source and sink nodes so you could lift data from storage as a simulated data acquisition device and output data straight to storage?
