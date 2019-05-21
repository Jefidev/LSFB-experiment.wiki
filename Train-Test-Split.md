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
| **input_dir** | Directory containing the needed data for the task|
| **output_dir** | Directory where the results will be saved|
| **classpath** | Path of the class to use for the preprocessing |

# Module
Documentation for each data preprocessing module available.

## MiddleImage
**Input** : Directory of GIF images where each differents GIF are located in a folder named as their label.

**Process** : All gif will be loaded and the image in the middle of the GIF will be extraced

**Output** : An image for all the GIF provided in input along with a CSV containing the path of each images and their label.

**Classpath**:
```
preprocessing.middle_image.MiddleImage
```