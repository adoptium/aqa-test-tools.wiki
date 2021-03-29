## README for TRSS Machine Learning Project

The goal of Test Result Summary Service (TRSS) Machine Learning Project is to suggest possible related GitHub issues when a nightly/weekly test fails.  It also serves as a preliminary trial to introduce MLOps into our system, as we consider other problems that we could potentially solve (as discussed in this "[Learning About Deep Learning presentation](https://www.crowdcast.io/e/learning-about-deep)").

* Both the ML training and deployment projects are implemented using Python 3 with [Anaconda](https://www.anaconda.com/).
* ML model training project utilizes sklearn, tensorflow, numpy, pandas, and several other packages to process data and train the model.
* ML deployment project deploys the model saved from ML training project with Python [Flask](https://flask.palletsprojects.com/). 
* [TRSS](https://trss.adoptopenjdk.net/) code lives in this [aqa-test-tools repository](https://github.com/adoptium/aqa-test-tools) and communicates with ML deployment server through RESTful API, and the ML deployment server may need to be set up for internal and external TRSS separately.

It will be useful for you to familiarize yourself with some or all of the tools listed above.

Currently: 
* training data is collected manually, we need to change it into an automatic process with monitoring related GitHub repo issues real-time.
* we process the training data with tf-idf (term frequency–inverse document frequency), the accuracy could be further improved with more advanced algorithms.



***

Lan Xia, Longyu Zhang, Sophia Guo and Shelley Lambert are mentors on this project.