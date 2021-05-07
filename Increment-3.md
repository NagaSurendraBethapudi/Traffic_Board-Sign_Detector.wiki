# Traffic Board Sign Detector

***
## Video Link :

Project Intro
[Part 1](https://drive.google.com/file/d/10bLT0pG4dBbKDJM3Zh2ODfVjM36mryLP/view?usp=sharing)

Increment 2
[Part 2](https://drive.google.com/file/d/1yje90RqF3U5pM1IGa5UbLb9xoWaskfgF/view?usp=sharing)

Increment 3
[Part 3](https://drive.google.com/file/d/1ogYYy_ZCvZ55juxZIqaNRsqKKtT8leI7/view?usp=sharing)

#### Team Member1 

Name : Naga Surendra Bethapudi
, mail Id : sbggp@umsystem.edu

#### Team Member2 

Name : Kesava Sai Krishna Puligadda
, mail Id : kpm5h@umsystem.edu

#### Team Member3

Name : Sai Krishna Yarraguntla
, mail Id : sykvr@umsystem.edu

#### **Objective** : 
Developing a model which predicts the traffic signal board based on images or videos.

#### Work Flow : 
![Work Flow ](https://github.com/NagaSurendraBethapudi/Traffic_Board-Sign_Detector/blob/main/Increment%201/Documentation/Workflow%20of%20project.PNG)


## Steps followed in this project
1. Importing the libraries and data.
2. Overlook into data.
3. Building a CNN model and finding the accuracy.
4. Accuracy and loss plots over train and test data
5. Saving the model.
6. Building a GUI by using above sequential model
7. Creating tkinter:
   * Design
   * Prediction function
   * Display prediction
   * Upload an Image
8. Recorded a video in external device.
9. Converted the video to frames using ffmeg.
10. Passed every frame to the model and labeled the model prediction on the images.
11. By using Open CV passed the video to the model and printed the predictions on the image. 

## 1. Importing the libraries and data

![](https://github.com/NagaSurendraBethapudi/Traffic_Board-Sign_Detector/blob/main/Increment%202/Screen%20shots/Step1.PNG)

![](https://github.com/NagaSurendraBethapudi/Traffic_Board-Sign_Detector/blob/main/Increment%202/Screen%20shots/Step1_2.PNG)

## 2. Overlook into data 

![](https://github.com/NagaSurendraBethapudi/Traffic_Board-Sign_Detector/blob/main/Increment%202/Screen%20shots/Step2_1.PNG)

![](https://github.com/NagaSurendraBethapudi/Traffic_Board-Sign_Detector/blob/main/Increment%202/Screen%20shots/Step2_2.PNG)

![](https://github.com/NagaSurendraBethapudi/Traffic_Board-Sign_Detector/blob/main/Increment%202/Screen%20shots/Step2_3.PNG)

## 3. Building a CNN model and finding the accuracy

![](https://github.com/NagaSurendraBethapudi/Traffic_Board-Sign_Detector/blob/main/Increment%202/Screen%20shots/Step%203_3.PNG)

![](https://github.com/NagaSurendraBethapudi/Traffic_Board-Sign_Detector/blob/main/Increment%202/Screen%20shots/Step3_4.PNG)

## 4. Accuracy and loss plots over train and test data

![](https://github.com/NagaSurendraBethapudi/Traffic_Board-Sign_Detector/blob/main/Increment%202/Screen%20shots/step%204_1.PNG)

![](https://github.com/NagaSurendraBethapudi/Traffic_Board-Sign_Detector/blob/main/Increment%202/Screen%20shots/step%204_2.PNG)

## 5. Saving the model.

## Building a GUI using above sequential model

![](https://github.com/NagaSurendraBethapudi/Traffic_Board-Sign_Detector/blob/main/Increment%202/Screen%20shots/step%205_1.PNG)

![](https://github.com/NagaSurendraBethapudi/Traffic_Board-Sign_Detector/blob/main/Increment%202/Screen%20shots/step%205_2.PNG)

![](https://github.com/NagaSurendraBethapudi/Traffic_Board-Sign_Detector/blob/main/Increment%202/Screen%20shots/step%205_3.PNG)

![](https://github.com/NagaSurendraBethapudi/Traffic_Board-Sign_Detector/blob/main/Increment%202/Screen%20shots/step%205_4.PNG)

## Some random outputs

![](https://github.com/NagaSurendraBethapudi/Traffic_Board-Sign_Detector/blob/main/Increment%202/Screen%20shots/Detector%20-%204.PNG)

![](https://github.com/NagaSurendraBethapudi/Traffic_Board-Sign_Detector/blob/main/Increment%202/Screen%20shots/Detector%20-%205.PNG)



***

<h1><center> Increment -3 (Image detection from video) </center></h1>

## 8. Recorded a video in external device.
[Input Video](https://drive.google.com/file/d/1nhNav9Jxb94P7FvTpcssORKYXSJ6ioXz/view)

## 9.Converted the video to frames using ffmeg.
![](https://github.com/NagaSurendraBethapudi/Traffic_Board-Sign_Detector/blob/main/Increment%203/Screen%20Shots/ffmpeg.JPG)

## 10. Passed every frame to the model and labeled the model prediction on the images.
```
for image_path in glob.glob(r'C:\Users\suren\Pictures\Camera Roll\Traffi_Signs\*.png'):
    imgage1 = Image.open(image_path) #opening the every frame in the given path
    #Image Enhancement
    img = imgage1.resize((32, 32)) #resizing the images inorder to fit for model
    img = ImageOps.grayscale(img) #done grayscaling 
    img = ImageOps.equalize(img, mask = None) #done equalize before passing to model
    im = np.array(img) #converted arrays to image
    im = im/255 #Normalising the values between 0 and 1 instead of 0 and 255
    im = im.reshape(1, 32, 32, 1) #Reshaping the image of 1024 pixel to 32*32 1 dim
    #Image prediction
    predictions = model.predict(im) #Passing the image to the model
    classIndex = model.predict_classes(im) #predicting the Class Index
    #Recalling the pre-defined function
    ClassName = getClassName(classIndex) 
    #Image plotting
    plt.figure() 
    plt.imshow(imgage1)
    plt.title(ClassName) #Title of the image
```
## 10. By using Open CV passed the video to the model and printed the predictions on the image. 

![](https://github.com/NagaSurendraBethapudi/Traffic_Board-Sign_Detector/blob/main/Increment%203/Screen%20Shots/Code%20for%20prediction%20with%20OpenCV.JPG)


## 11. Output

[Input Video ](https://drive.google.com/file/d/1nhNav9Jxb94P7FvTpcssORKYXSJ6ioXz/view)

[Output Video ](https://drive.google.com/file/d/18OC1aweRrJ7kha6eYTE4WErzCjAF1TkP/view)


![](https://github.com/NagaSurendraBethapudi/Traffic_Board-Sign_Detector/blob/main/Increment%203/Screen%20Shots/prediction.jpg)

![](https://github.com/NagaSurendraBethapudi/Traffic_Board-Sign_Detector/blob/main/Increment%203/Screen%20Shots/Video-Output.jpg)

#### Learnings:
1. About Models 
2. GUI
3. PIL
4. Processing video without open CV

#### Challenges:
1. Building GUI
2. Processing video without open CV

#### References: 
* Training data : https://www.kaggle.com/shivamsinghal1012/traffic-sign-data-set
* https://realpython.com/python-gui-tkinter/
