In order to create an experiment, you have to create a configuration file describing it. The file will contains various information such as the name of the module you want to use. Here you will find explaination about the configuration file and the existing modules.

# Generic configuration file and behavior

By default, an experiment requires some default information in order to accomplish its job.

```
{
  "randomstate": 42,
  "experiment_name": "foo"
}
```

| **Field**        | **Description** |
|--------------|-------------|
| **randomstate** | Integer used for the initialization of the random of the experiment    |
| **experiment_name** | Name of the current experiment. A folder will be created with this name and will be the working directory of the experiment    |

The configuration file will also contains information about the steps that will be executed :
```
{
  "randomstate": 42,
  "experiment_name": "foo",

  "data_processing": {...},
  "train_test_split": {...},
  "model": {...},
  "result_analysis": {...},
}
```

| **Field**        | **Description** |
|--------------|-------------|
| **data_processing** | Configuration for the preprocessing step|
| **train_test_split** | Configuration for the train test split  step|
| **model** |Configuration for the model training and testing |
| **result_analysis** | Configuration for the analysis of the result |

The content of these configuration block are explicited in the following section :
* [Data Preprocessing](https://github.com/Jefidev/LSFB-experiment/wiki/Data-Processing)
* [Train/Test Split](https://github.com/Jefidev/LSFB-experiment/wiki/Train-Test-Split)
* [Model](https://github.com/Jefidev/LSFB-experiment/wiki/Model)
* Result Analysis

# Running an Experiment

First you need to clone or fork this repositor. The structure you will find is the following : 

| **Element**        | **Description** |
|--------------|-------------|
| **builders** | Directory containing all the pipeline_builders. Pipeline builders is where the configuration file is read in order to create all the needed ressources to run the experiment. The default one is, usually, enough|
| **data_sequence** | Store all the object representing a train or a test set. In Keras you will use the [sequence](https://keras.io/utils/) object in order to implement them|
| **experiments** |Folder where the results of each of your experiments will be saved. It is also a good place for storing jupyter-notebooks|
| **models** | Folder containing all the model module implemented. |
| **preprocessing** | Folder containing all the preprocessing module implemented. |
| **ressources** | Folder containing the _config.json_ file describing the experiment to run|
| **results_analysis** | Folder containing all the analysis module implemented. |
| **train_test_split** | Folder containing all the train test split module implemented. |
| **utils** | Here is the good place to store some of your custom classes or function |

[_Pipenv_](https://github.com/pypa/pipenv) is use to manage the virtual env and dependencies. In order to install all the required library you can run a :

```
pipenv install
```
In order to run a experiment, you have to modify the configuration file in order to describe the experiment you want to run. Then you could launch it by doing : 

```
pipenv run python main.py
```

