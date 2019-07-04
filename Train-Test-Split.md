Train Test Split modules take care of the separation of the data into a training set and a test set. All Train Test Split module must implement all the methods of the **BaseSplitter** class. If you are interested in the development of custom modules, read the [Developer Guide](https://github.com/Jefidev/LFSB-experiment/wiki/Developers)

# Base Information

```
train_test_split:{
  "train_split": 0.8,
  "data_directory": "/foo",
  "splitter_class": "path.to.class",
  "test_classpath": "path.to.testclass",
  "train_classpath": "path.to.trainclass"
}
```

The class also use the **randomstate** value declared at the root of the configuration file in order to make determinist splits.

| **Field**        | **Description** |
|--------------|-------------|
| **train_split** | Percentage of data that would be selected for the training set (0.8 = 80%)|
| **data_directory** | Directory containing the preprocessed data that would be split|
| **splitter_class** | Import path of the class that will take care of splitting the data into two sets|
| **test_classpath** | Import path of the class that will contain the test data|
| **train_classpath** | Import path of the class that will contain the train|

# Module
Documentation for each Train Test Split module available.

## TripletLossSplitter
**Input** : Directory of GIF images where each differents GIF are located in a folder named as their label.

**Process** : All gif will be loaded and the image in the middle of the GIF will be extraced

**Output** : An image for all the GIF provided in input along with a CSV containing the path of each images and their label.

**Classpath**:
```
train_test_split.base_splitter.TripletLossSplitter
```