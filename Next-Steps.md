## **Finding ways to detect the reference object**
To compute the overall length of a weapon, after finding its length in pixels, we need to compare its size with the one of a [reference object](https://pyimagesearch.com/2016/03/28/measuring-size-of-objects-in-an-image-with-opencv/) whose exact size is known in millimeters.
Currently, this part is not implemented, so the only thing we get from the algo is the overall length in pixels.

**Ideas** 🔽 
- Canny edges & Hough Transform to detect a rectangle (suppose we use a credit card as a reference object)
- [Features matching](https://docs.opencv.org/4.x/dc/dc3/tutorial_py_matcher.html)
- Convolution between the image and a filter with the shape of the reference object (computationally tricky because the scale and the orientation of the object in the image may vary) 
- Building a deep learning model to detect the reference object (it would take much more time to create the dataset, train the model, etc.)


## **Measuring the length of the barrel**
The tricky part is to **detect the barrel** because every gun has several specificities and they make it very hard to localize the entire barrel, even for experts.

Take a look at this image, from the **Weapons and Explosives Central Service (SCAE)** of the French Ministry of Interior 🔽 

![gun_barrel](https://user-images.githubusercontent.com/95440379/182821330-026a3c53-3970-467b-9cfd-bab2383a778e.png)


**Ideas** 🔽 

1. Creating a deep learning model to learn how to recognize barrel on gun images

    → Create a dataset for instance segmentation (tricky because no data for for barrel segmentation -> we need to create our own data, takes time)
    
    → Train the model and apply it 

    → Compute its length using the same reference object 

2. Using Computer Vision techniques that will look for clues to discover where the barrel starts and ends.

    → Use the initial classification from Basegun V1 in order to know which clues the algorithm will have to search for

    → Try to detect a pattern in order to approximate the location of the barrel



## **Approximate the inaccuracy of the measurement**

It will be very important to evaluate precisely how inaccurate our algorithm CAN be. Indeed, wrong measurements might lead to serious mistakes for the police officers.

An error of a few centimeters can drastically change the outcome of a situation : the firearm could be considered more (or less) dangerous than in reality.
