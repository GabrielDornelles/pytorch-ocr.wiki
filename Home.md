# Training Guide

This section explains how to setup the data and how to start training new models. 

## 1. Data Setup

The data setup is simple.

if you want to use ```CTCLoss``` (recommended if your dataset is composed of images with a small amount of text):
- Create a directory named ```dataset``` at the root of your project. This is configurable at ```configs/config.yaml``` under the parameter:

    ```
    dataset:
        dataset_dir
    ```
- [**TARGETS**] - Put your images there and name the image with the corresponding caption (e.g if the text in your image is 'puppy', your image must be named puppy.jpg).
- [**PADDING**] - Make sure your data has a fixed number of characters, if one of your images is named 'puppy' which has 5 characters, every image must have 5 characters (this happens because we train in batches). To overcome this problem, take your longest caption and fix the others using a character to represent this padding. 
For example, say your longest caption is 'strawberry', then every caption must have 10 characters, and you can use say ```'-'``` or any character (or even a string like 'PAD') to represent this padding, the model will learn this.

if you want to use ```CrossEntropyLoss```, just make the same as above, but [**PADDING**] will be done automatically, so your captions don't need to be manually fixed. Ideally, both loss functions will achieve a very close accuracy in your dataset.

Here is an example of how your dataset directory should look like:

<p align="center">
  <img src="https://user-images.githubusercontent.com/56324869/215515519-075ee6eb-94b2-406f-b467-6bf57f4f7784.png" />
</p>

## 2. Training

Run ```train.py``` and the model will train using the configuration that is written in ```configs/config.yaml```.

## 3. Inference

After trained, a model will be saved at disk at ```./logs/crnn.pth```. You can load this model and make inference of new images at ```inference.py```.
