


# Introduction to Machine Learning Classification: K-Nearest Neighbors  
*by Jonathan Lai*
	
## Introduction

Machine learning has been around for quite some time now, but has had many advancements in recent years. Applications of machine learning nowadays are plentiful and diverse, from automated application screening in the corporate world to autonomous navigation in modern day vehicles. ChatGPT, “an AI-powered chatbot,” which has been all the hype recently, also has its roots in machine learning (Hetler). Machine learning has many practical applications, but what exactly is machine learning and how does it work? In this article, I will discuss the fundamental concepts of machine learning and then go through a concrete example of a machine learning algorithm known as K-Nearest Neighbors.

## Machine Learning Classification

While there are multiple categories of machine learning, I will focus on classification for this discussion. Our goal is to determine which type something belongs to. For example, a classification problem could be: given an iris with known petal width and sepal length, is it a Setosa species or a Versicolor species? A machine learning model could predict the species of our iris after receiving the inputted values of petal width and sepal length. How is it able to do this? First, we need to discuss what a machine learning model is, what it means to train it, and ultimately how it's used for classification.

A machine learning model is one that can be “trained to recognize certain types of patterns (QuinnRadich).” Training the model requires a dataset and an algorithm to learn by. For the iris classification example above, our data would be a list of irises with their corresponding petal width and sepal lengths (the features) and their true species type (the labels). An algorithm then interprets this iris data, creating a trained model that could be used for predicting the label of unknown species based on given petal widths and sepal lengths. There are countless machine learning algorithms with their own ways to train and predict, but the one I will talk about today is k-Nearest Neighbors, or k-NN.

## K-Nearest Neighbors Algorithm

The k-Nearest Neighbors machine learning algorithm is one that uses “proximity to make predictions about [an unknown] data point.” (IBM) That is, the algorithm relies on the heuristic that data points that are close to each other are likely to have the same label. Take a look at figure 1 and with your best intuition, what would you guess the shape of “?” to be?

<img width="347" src="https://lh6.googleusercontent.com/JaZFQ7XEaimw2qvIeq2d4VD3iyUUYnQwNzD4VhI2AiHcc9wloBxnkGB_8v2XYtw2kUrRSJPPOqVAyhtL7aWEEGUsVemhnfkT6SgLsmFJDPs1htymLaBnamFP2wXtt0aZNsPvVxyA-834My0HbB_Xp2Q">

![](https://lh6.googleusercontent.com/JaZFQ7XEaimw2qvIeq2d4VD3iyUUYnQwNzD4VhI2AiHcc9wloBxnkGB_8v2XYtw2kUrRSJPPOqVAyhtL7aWEEGUsVemhnfkT6SgLsmFJDPs1htymLaBnamFP2wXtt0aZNsPvVxyA-834My0HbB_Xp2Q)

Because the “?” data point lies close to other triangles, you would probably guess it's also going to be a triangle. This is exactly what the K-Nearest Neighbors algorithm does for classification. You might be wondering how the metric of “closeness” is computed. The most basic method is the Euclidean Distance, which calculates the length of the line segment between two points on a plane. 

The ‘k’ in k-Nearest Neighbors represents how many known data points the algorithm should check before determining what the label is of the unknown data point. For example, if k is 1 (1-NN), the algorithm would assign the unknown data point the same label of its **immediate** nearest neighbor. If k is 3 (3-NN), the algorithm would look at the unknown point’s nearest **three** neighbors and determine the resulting label. 

<img width="347" alt="wiki_article_fig_2" src="https://user-images.githubusercontent.com/78984450/227701548-9b5750e6-7679-40c4-ba16-26bc6bcb64c8.png">

Notice that it's not always the case that the nearest neighbors agree on the label. In these situations, a majority vote is done amongst the nearest neighboring points. In figure 2, we can see that the three points closest to the unknown data point (star) consists of two green points and one blue point. Because the majority is green, a 3-NN model would deem this unknown data point green. Then for a 6-NN model, the nearest 6 points to the star include 4 blue and 2 green, so it would classify the star as blue.

## Discussion

Based on the examples discussed above, it is clear that kNN is relatively simple to implement, and the ability to vary the parameter k makes tuning the kNN model straightforward. Furthermore, k-Nearest-Neighbors is a nonparametric model, which means it relies on no underlying assumptions about the data (like its distribution). This makes kNN very robust to noisy data.

However, there are also some key drawbacks to this algorithm. Our iris example discussed only had two features: petal width and sepal length. What if our dataset had ten, or even a hundred features? Calculating distance between points becomes increasingly computationally expensive as we increase the number of dimensions. Furthermore, finding many neighbors for each data point (as **k** increases) will also slow the algorithm down immensely.

## Closing Remarks

K-Nearest-Neighbors is only one algorithm out of many techniques that machine learning users might use. More classification methods include logistic regression, support vector machines, and trees. The user would choose an appropriate model based on their research purpose and the data they have. While kNN requires labeled data to assign classes, there are methods that train on data without labels, such as EM (Expectation-Minimization) or K-Means. This category of machine learning algorithm is called unsupervised learning, while kNN falls under supervised learning. 

This discussion is merely the tip of the iceberg about machine learning. Those who are interested in diving deeper should definitely explore k-Nearest-Neighbors and other classification techniques with real data in order to truly see what machine learning is capable of.

## Citations

QuinnRadich. “What Is a Machine Learning Model?” Microsoft Learn, [https://learn.microsoft.com/en-us/windows/ai/windows-ml/what-is-a-machine-learning-model](https://learn.microsoft.com/en-us/windows/ai/windows-ml/what-is-a-machine-learning-model)

“What Is the K-Nearest Neighbors Algorithm?” IBM, [https://www.ibm.com/topics/knn](https://www.ibm.com/topics/knn).

[Figure (2)] Jean-Christophe, Chouinard. “K-Nearest Neighbors (KNN) in Python.” JC Chouinard, https://www.jcchouinard.com/k-nearest-neighbors/. 

Hetler, Amanda. “Bard vs. CHATGPT: What's the Difference?” WhatIs.com, TechTarget, 8 Feb. 2023, [https://www.techtarget.com/whatis/feature/Bard-vs-ChatGPT-Whats-the-difference](https://www.techtarget.com/whatis/feature/Bard-vs-ChatGPT-Whats-the-difference).
