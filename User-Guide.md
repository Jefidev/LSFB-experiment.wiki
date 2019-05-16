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
* Data Processing
* Train/Test split
* Model
* Result Analysis

# Running an Experiment

First you need to clone or fork this repositor. The structure you will find is the following : 

```
.
+-- builders
+-- data_sequence
+-- experiments
+-- models
|   +-- base_model.py
+-- preprocessing
|   +-- base_preprocessing.py
+-- ressources
|   +-- config.json
+-- results_analysis
|   +-- base_results_analysis.py
+-- train_test_split
|   +-- base_splitter.py
+-- utils
+-- Pipefile
+-- main.py
```

