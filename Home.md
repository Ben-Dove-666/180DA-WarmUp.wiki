# Contour box for video WIKI

Have you ever seen a security footage like the one below?

<img src="https://www.zdnet.com/a/img/resize/be1554fb8d3abd941cbc81f5485b7690bbb32d13/2017/07/28/70f94cac-cb0d-4c55-845b-0261a2464bb9/nec.jpg?auto=webp&width=1280" width="500" height="300">

Notice how the surveillance camera is able to recognize the human faces in the picture and draw a contour box outside each recognized face. In some cases, the camera is even able to label the face as a VIP or blacklisted. 

Now I am not here to discuss the ethics of surveillance cameras being able to tell who you are. Rather, I am here to teach you how to apply a contour box outside a desired object in a streaming video.

## What You will learn:
### how to draw a contour box outside of a mono-colored object during a live stream captured by your laptop

## What you need:
* A working laptop with a webcam 
* Anaconda installed (if you don't have anaconda installed, please visit their official website for download instructions:https://docs.anaconda.com/anaconda/install/index.html)


### step 1: setting up the environment, installing OpenCV2

Let's get right into it!

Before we start the project, it is a good practice to create an virtual environment for the project. 