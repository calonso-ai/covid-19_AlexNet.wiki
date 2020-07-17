We represent the evolution of the Accuracy for the train and validation set of the three models:

     - CNN simple
     - CNN simple with Data Augmentation
     - AlexNet

![Accuracy evolution](https://user-images.githubusercontent.com/42323322/87779125-96107a80-c82c-11ea-9656-7644be2e35f5.png)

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


# Referencias

1.  https://stackoverflow.com/questions/26649716/how-to-show-pil-image-in-ipython-notebook
2.  https://github.com/casperbh96/COVID-19-Detection/blob/master/Deep_Learning_for_COVID_19.ipynb
3.  https://www.sciencedirect.com/science/article/pii/S0010482520301645
4.  https://stackoverflow.com/questions/50243709/how-to-convert-a-1-channel-image-into-a-3-channel-with-pil
5.  https://github.com/casperbh96/COVID-19-Detection/blob/master/Deep_Learning_for_COVID_19.ipynb
6.  https://engmrk.com/alexnet-implementation-using-keras/?utm_campaign=News&utm_medium=Community&utm_source=DataCamp.com
7.  https://towardsdatascience.com/building-convolutional-neural-networks-in-python-using-keras-7e4652f6456f
8.  https://towardsdatascience.com/image-detection-from-scratch-in-keras-f314872006c9
9.  https://keras.io/api/preprocessing/image/
10. https://pillow.readthedocs.io/en/4.2.x/reference/Image.html
11. https://stackoverflow.com/questions/37631611/python-how-to-resize-an-image-using-pil-module
12. https://www.learnopencv.com/understanding-alexnet/
13. https://www.mydatahack.com/building-alexnet-with-keras/
14. Loey, M.; Smarandache, F.; M. Khalifa, N.E. Within the Lack of Chest COVID-19 X-ray Dataset: A Novel Detection Model 
     #Based on GAN and Deep Transfer Learning. Symmetry 2020, 12, 651.
15. https://d2l.ai/chapter_convolutional-modern/alexnet.html
16. Loey, M.; Smarandache, F.; M. Khalifa, N.E. A Deep Transfer Learning Model with Classical Data Augmentation and CGAN 
     #to Detect COVID-19 from Chest CT Radiography Digital Images. Preprints 2020, 2020040252 (doi: 10.20944/preprints202004.0252.v1)
17. https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5479722/    
18. https://stackoverflow.com/questions/54589669/confusion-matrix-error-classification-metrics-cant-handle-a-mix-of-multilabel