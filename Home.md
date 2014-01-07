WELFARE stands for "Web-level Facial Recognition", which provides a complete list of tools for facial recognition tasks, including face detection, alignment, encoding, and classification. WELFARE targets for the unconstrained face recognition in natural environments, where faces are collected from the Internet.

Keywords: Cascade Classifier, Landmark Detection, Alignment, Dense SIFT, PCA, Bag-of-Visual-Words(BOVW), Vector of Locally Aggregated Descriptors(VLAD), SVM, randomized KD-Tree.

# Overview

The unconstrained face recognition is considered to be one of the most difficult tasks in computer vision. It usually involves the following steps: face detection, alignment, representation and classification. WELFARE uses multiscale-LBP to detect faces in photos, as well as eight facial landmarks. The detected face is aligned into a canonical form with eyes and mouth horizontally posed. After face is detected and aligned, it is represented by local features(DSIFT), and then encoded into compact vector(VLAD) for efficient searching and classification. Lastly WELFARE utilizes randomized-KDTree to find one (or several) most similar faces according to the similarities of their compact vectors. WELFARE can also identifies the input face as a specific person using SVM, given a pre-trained face database, such as PubFig, LFW, etc.

![A overview of WELFARE](https://raw.github.com/t0nyren/welfare/master/data/wiki/overview.png)

# Details

## Face Detection

## Facial Landmark Detection

## Face Alignment

## Dense SIFT Descriptor Extraction

## PCA Dimension Reduction

## Bag-of-Visual-Words Encoding

## Vector of Locally Aggregated Descriptors(VLAD) Encoding

## Classification via linear SVM

## Similarity search via randomized KD-Tree

# Results

# Acknowledgement

# References
