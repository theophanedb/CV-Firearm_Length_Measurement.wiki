## **Finding ways to detect the reference object**
To compute the overall length of a weapon, after finding its length in pixels, we need to compare its size with the one of a reference object whose exact size is known in millimeters.
Currently, this part is not implemented, so the only thing we get from the algo is the overall length in pixels.

Ideas 🔽 
- Canny edges & Hough Transform to detect a rectangle (in the case where we use a credit card as reference object)
- Features matching
- Convolution between the image and a filter with the shape of the reference object (computationally tricky because the scale and the orientation of the object in the image may vary) 
- Building a deep learning model to detect the reference object (it would take much more time to create the dataset, train the model, etc.)


## **Measuring the length of the barrel**
The tricky part is to **detect the barrel** because every gun has several specificities and they make it very hard to localize the entire barrel, even for experts.

Take a look at this image, from the **Weapons and Explosives Central Service (SCAE)** of the French Ministry of Interior 🔽 

![gun_barrel](https://user-images.githubusercontent.com/95440379/182821330-026a3c53-3970-467b-9cfd-bab2383a778e.png)
