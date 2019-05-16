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