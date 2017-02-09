Data storage is a critical component of running an experiment, and I'd like to get it right™.

A connection to data storage is persistent throughout a session of an experiment. It is then the experiment manager's duty to maintain this connection and provide task implementations the ability to read to and write from storage.

## Layers

### Bottom Layer

At the bottom layer of abstraction, there is the generic code/library allowing for saving data. Examples:

- h5py for managing HDF5 files
- sqlalchemy for managing a SQL database
- Python stdlib file IO for a filesystem-based storage scheme

### Middle Layer

A layer above that is (AxoPy) code for using those libraries to support a specific storage scheme for experiments. For h5py or a filesystem example, there would be a class that enforces a specific hierarchical structure like the following and provides a relatively nice interface for browsing it and getting data from it:

```
participant/
    task/
        run/
            trial/
                dataset
                dataset
                ...
```

In the SQL case, this middle layer would essentially be the schema(?).

This layer is important because it would most likely serve as a nice interface for data analysis after the experiment is run.

### Top Layer

At the top, there is a layer that is exposed to task implementations that works with any middle layer implementation. For example, a task declares that it has several kinds of trial data to store: raw electro[...]graphical data, cursor positions, and maybe trial state flags. Each of these have different sampling rates and potentially different underlying data types, so they can't really be effectively stored as a single array. Instead, each of these task outputs go to "nodes" in the storage system. The task/experiment management can point these nodes to the correct locations (e.g. iterate trial number, change task name), but the task simply streams the appropriate data to each node.


## HDF5 Middle Layer

HDF5 files are simply a set of groups and datasets. Groups are analogous to folders and datasets are analogous to files, except all groups and datasets can be given attributes. The attributes make HDF5 files "self-documenting" meaning you can browse a nicely created file without a README.

HDF5 files can be opened with different modes (e.g. 'r', 'r+', 'w', etc.). I think in experiment conditions, 'a' should always be used.

Each group can be either created, gotten, or required. Require creates a group if it doesn't exist and gets if it does. I think this will always be used.

The "nodes" described above can be pretty easily implemented, though one complication is the distinction between what should be a dataset and what should be an attribute. We'll probably at least want tasks to be able to set attributes at the task, run, and trial levels. Creating datasets always at the trial level is a bit overkill for "processing" tasks that might aggregate data over a whole run and produce a single model training dataset -- this would be more of a run of the processing task, but it's probably fine to have runs with a single trial. Working around this would probably bring in unnecessary complication.

# Psudeocode

```python
class GestureTAC(RequireParticipantTask):
    gesture_training_data = require(TrainngDataSelectionTask)

    class TaskStorageData(get_messaging_mixin()):
        # somehow automatically get required references
        # also not sure if this get_messaging_mixin actually works
        some_specific_field = some_specific_type


class ThisExperiment(Experiment, QTGui, QTMessaging):
    emg_stream = EMGStream()
    storage_stream = SQLStorageStream('./sql_file.sql')
    participant = ParticipantTask()
    gesture_training_data = TrainngDataSelectionTask()


class StorageStreamBase()
    def add_to_experiment(Experiment):

        for task in Experiment.task:
            task_table_columns = []
            for data in task.TaskStorageData:
                # "required"  data automatically creates a foreign key or 
                # something. 
                task_table_columns.append((data, type))
            self.add_table(task_table_columns)

            trial_table_columns = []
            for message in task.messages.get_by_reciever(self):
                # not sure how to actually get which messages are plumbed into
                # the StorageStream per task, but assume we can get them
                for field,field_type in connection:
                    trial_table_columns.append(field,field_type)
                    # some better naming scheme, too
            self.add_table(trial_table_columns)

    def recieve_message_base(task,message):
        # sample/structure of callback for recieve_message that occurs every
        # iteration of the trial control loop
        self.get_trial_table_by_task(task).write(row=message.time, **message.fields)

    def start_task(task):
        # somehow specify what is written at the start of task, like the 
        # requirements, and what is written at the nd, like some statistics
        required_data_values = {}
        for required_data in task.TaskStorageData.required:
            required_data_values[required_data] = self.experiment.get(required_data)
        task.set_required_data(required_data_values)
        self.get_task_table_by_task(task).write(data)

class SQLStorageStream(StorageStreamBase):
    def create_table():
        # call SQLAlchemy
```

Tasks need to prepare/start, finish/cleanup, pause, cancel.
Tasks need to be assigned a run index, getting data from other tasks must also specify run?
Experiment (not persistent) needs to track sessions?


