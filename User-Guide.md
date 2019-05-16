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

.
+-- _config.yml
+-- _drafts
|   +-- begin-with-the-crazy-ideas.textile
|   +-- on-simplicity-in-technology.markdown
+-- _includes
|   +-- footer.html
|   +-- header.html
+-- _layouts
|   +-- default.html
|   +-- post.html
+-- _posts
|   +-- 2007-10-29-why-every-programmer-should-play-nethack.textile
|   +-- 2009-04-26-barcamp-boston-4-roundup.textile
+-- _data
|   +-- members.yml
+-- _site
+-- index.html