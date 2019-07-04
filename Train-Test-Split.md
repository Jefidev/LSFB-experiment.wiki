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
**Input**: Directory containing the images to process and a CSV called _label.csv_ containing a column with the path of the images and the label of the images. 

**Process**: Sample images for the training set. The remaining images are used in order to create a test set.

**Output**: A training set for triplet loss model (containing triplet of images) and a test set. Those classes are available in two member variable of the class called _train_ and _test_

**Classpath**:
```
train_test_split.base_splitter.TripletLossSplitter
```