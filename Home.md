# Machine Learning Experimentation Pipeline

Creating complex machine learning model could be time consuming. Oftenly all the experiments are made in a standalone python script making code reutilisation complicated and leading to undecipherable script. In order to avoid that, we proposed a conceptual framework that could be use in any language and with any technologies. 

This git repository provide an implementation of this framework with the language python. The main idea is to provide a structure with the right level of abstraction enabling everyone to add code for their own experiment and to easily change the parameters and module used for the experiment by editing a configuration file.

## Structure of an Experiment

In machine learning, an experiment contains always de same steps and all the steps are following each others.

![Pipeline machine learning](https://image.noelshack.com/fichiers/2019/20/1/1557740631-ml-pipeline.png) 

* **Data preprocessing** : the step were the raw data are tranformed in order to be fed into a model,
* **Train/Test generation** : The preprocessed data should be split in a training set and a test set. The way these data should be split will be expressed at this step,
* **Model training** : Training the model with the train set,
* **Model Testing** : Evaluate the test set,
* **Result Analysis** : Step that will take the prediction of the model on the test set and compute metrics, visualizations

Not every steps are 

## Data workflow and checkpoints