The data processing step is where you are going to clean your data before sending them to the model. There is a lot of way to perform data processing it is very likely that the default module developed are not suited for you case. You can easily develop your own module. To do that, read the [Developer Guide](https://github.com/Jefidev/LFSB-experiment/wiki/Developers)

# Base Information
These informations should always appear in the configuration file for the data_processing :

```
data_processing:{
  "input_dir": "/foo",
  "output_dir" : "/bar",
  "classpath": "preprocessing.base_preprocessing.BasePreprocessing"
}
```

| **Field**        | **Description** |
|--------------|-------------|
| **input_dir** |  |
| **output_dir** |    |
| **classpath** |    |

# Module