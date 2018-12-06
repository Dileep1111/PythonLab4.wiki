## Python and Deep Learning Programming Lab Assignment 4



**Github link:**.   https://github.com/Dileep1111/PythonLab4/wiki/Home/_edit


**YoutubeLink:**.   https://youtu.be/fjwGKu9CLJQ

**Lab ID**:7



Student Name : Dileep Kumar . 

Student ID: 8

Student Name: Sireesha Pandala

Student ID: 22


**_Introduction_**:

To apply CNN, LSTM and RNN models on text and image datasets for Text and Image Classification.
Objective:

Implementing the Text Classification using the CNN Model on text dataset.
_Approaches:_

   
For Text Classification using CNN we have used the Positive and Negative Polarity datasets.First of all we have loaded preprocessed polarity data from files, split the data into words and generate labels and returns vectors, labels, vocabulary, and inverse vocabulary.
Split the processed data into train and test for our model.
The setup the CNN Model using Embedding of Size 256 using the vocabulary we created. We have set 3 convolutional layers of filter size 3 4 5 ,3 MaxPool layer, Relu activation function and then compile our model using Adam optimizer. Perform Model fitting on train data and evaluated the model score and accuracy.
Also plotted the Loss and Accuracy on graph.

Fist of all loaded the preprocessed file and extracted the input vectors, labels, vocabulary, and inverse vocabulary using the data_helprs.py file.

_Evaluation:_
After running the model for the for 15 Epochs, batch size of 80 and dropout of 50% we got the got the score and accuracy of 72% and 74% respectively.

![fig1](https://github.com/Dileep1111/PythonLab4/blob/master/ScreenShots/CNNutput.png?raw=true)

Loss and 

CNN Model is very good for Text Classification.

_Objective:_
Implementing the Text Classification using the LSTM Model on text dataset.
_Approaches:_
For Text Classification using LSTM we have used the Positive and Negative Polarity datasets.First of all we have loaded preprocessed polarity data from files, split the data into words and generate labels and returns vectors, labels, vocabulary, and inverse vocabulary.
Split the processed data into train and test for our model.
The setup the LSTM Model using Embedding. Add the LSTM layer of 100 with dropout 20% .Added the Dense of size 2 and activation used is sigmoid . Compile model using adam optimizer Perform Model fitting on train data and evaluated the model score and accuracy.
Also plotted the Loss and Accuracy on graph. The detailed explanation given below in workflow section.
Fist of all loaded the preprocessed file and extracted the input vectors, labels, vocabulary, and inverse vocabulary using the data_helprs.py file.

_Evaluation:_
After running the model for the for 20 Epochs, batch size of 80 and dropout of 50% we got the got the score and accuracy of 69% and 50% respectively.

![fig2](https://github.com/Dileep1111/PythonLab4/blob/master/ScreenShots/lstmoutput.png?raw=true)

_Comparison Results:_
From the above models we got below Accuracy and Loss plots.

_CNN LOSS and ACCURACY_

![fig3](https://github.com/Dileep1111/PythonLab4/blob/master/ScreenShots/4CNN.png?raw=true)


![fig4](https://github.com/Dileep1111/PythonLab4/blob/master/ScreenShots/2CNN.png?raw=true)

LSTM LOSS AND ACCURACY

![fig5](https://github.com/Dileep1111/PythonLab4/blob/master/ScreenShots/5LSTM.png?raw=true)

![fig6](https://github.com/Dileep1111/PythonLab4/blob/master/ScreenShots/LstmLoss.png?raw=true)


_Observations:_

● CNN has achieved good validation accuracy with high consistency , LSTM gave average performance but not consistent as CNN.
● LSTM model architecture is not for deployment in production .
● CNN outperformed LSTM in training time.

_Objective:_

To apply CNN Model on Image Dataset.

_Approaches:_

For CNN model training and testing. I had used the small CFIR-10 dataset. CNN Model take input image for classification and follow it definitions.
We used the keras and Tensorflow as backend . Loaded the inbuilt CIFR-10 and created the CNN model with multiple Conv2D layer, Maxpooling and dropout layer.
Compile the model with loss categorical_crossentropy and optimizer rmsprop. Fitted the model on tain and test data for training. Calculated score and accuracy plotted same on graph.
First of all we have loaded the cifr-10 .The data, split between train and test sets,converts the vectors into binary class matrices.

_Evaluation:_
With 8 Epoch and batch size 32 we will give accuracy of 58 percent. We can improve the accuracy with more epochs.

![fig7](https://github.com/Dileep1111/PythonLab4/blob/master/ScreenShots/imgClassoutput.png?raw=true)



_Conclusion:_
We can see from below loss and Accuracy graph CNN performs very well on image datasets.
_Accuracy:_

![fig8](https://github.com/Dileep1111/PythonLab4/blob/master/ScreenShots/6Cifar.png?raw=true)


![fig9](https://github.com/Dileep1111/PythonLab4/blob/master/ScreenShots/3Cifar.png?raw=true)

