We represent the evolution of the Accuracy for the train and validation set of the three models:

     - CNN simple
     - CNN simple with Data Augmentation
     - AlexNet

![Accuracy evolution](https://drive.google.com/file/d/1YOsW30Rgo9He6sK2YyB3TVbWY0cfsh5s/view?usp=sharing)

In order to analyze the results, three elements will be taken as a reference, which we have previously calculated.

First, the evolution of precision has been represented, depending on the times, for the three models
analyzed. It is observed that the model that presents the best precision on the graph is the simple CNN model,
Achieving 99% accuracy rates for the train set. The second model that presents the best precision on the
Graphic # is AlexNet and, finally, we would have the simple CNN model with Data Augmentation.

Second, we have evaluated the models obtained, trained through the train set, on the set of
test. In this case it is observed that the model that presents the best results is AlexNet, obtaining a precision
General of the 88.88% model. Second, we see that the simple CNN model provides 84.44% accuracy
about the test suite and lastly the simple CNN model with Data Augmentation provides 80% accuracy.

Third, a confusion matrix has been generated for each model, and in particular AlexNet has shown a
100% accuracy in detecting COVID-19, since it detected the 15 cases corresponding to the virus. For his
side, the CNN Simple model predicted as HEALTHY a sample that belonged to COVID-19.

We can affirm that the simple CNN model presents overfitting since, on the train set it presents very
high precision, however, is not able to generalize equally well for other data sets.
Additionally, AlexNet presents a better precision ratio when classifying samples with COVID-19, which is the objective
main of this practice.

Therefore, it can be concluded that AlexNet generalizes and classifies the samples with COVID-19 better than the model
Simple #CNN, therefore, would be the best choice for COVID-19 detection.

# Choice of deep learning model.

To close the analysis section, it was decided to work with the AlexNet deep learning model [13] for different reasons:
1) It shows very good results when working with small Datasets [12], [14], [15], [16]
2) Even being a model with many convolutional layers, it allows working efficiently with images of high result.
3) It is one of the methods that obtain the best results when working with medical images [12], [14], [15], [16], [17].
4) Enter Dropout and Normalization layers to eliminate overfitting.
5) For future work, its architecture is optimized to work efficiently with GPUs.
