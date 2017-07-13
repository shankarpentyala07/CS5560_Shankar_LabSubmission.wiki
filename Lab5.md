### Conduct  and compare K-Means vs LDA 

### K-Means : 

![4](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Kmeans.JPG)

### LDA : 
![4](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Kmeans.JPG)

### Conduct and compare Different Feature Vectors

1)FV1: Data => NLP => TF==> Feature Vector

![1](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/FV_TF.JPG)



2)FV2: Data => NLP => TFIDF => Feature Vector

![2](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/FV_NLP_TFIDF.JPG)

3)FV3: Data => TFIDF  => Feature Vector

![3](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/FV_TFIDF.JPG)

Conduct and compare the following Classification Algorithms using different feature vectors (FV1, FV2, FV3)



### Naïve Bayes 
FV1: Data => NLP => TF==> Feature Vector 

Confusion matrix:
2.0  0.0  1.0  
1.0  1.0  2.0  
3.0  0.0  3.0  
Accuracy: 0.46153846153846156

FV2: Data => NLP => TFIDF => Feature Vector 

Confusion matrix:
3.0  0.0  0.0  
4.0  0.0  0.0  
6.0  0.0  0.0  
Accuracy: 0.23076923076923078

FV3: Data => TFIDF  => Feature Vector

Confusion matrix:
3.0  0.0  0.0  
4.0  0.0  0.0  
6.0  0.0  0.0  
Accuracy: 0.23076923076923078

### Random Forest 
FV1: Data => NLP => TF==> Feature Vector

Confusion matrix:
2.0  0.0  1.0  
1.0  2.0  1.0  
3.0  1.0  2.0  
Accuracy: 0.46153846153846156

FV2: Data => NLP => TFIDF => Feature Vector
 
Confusion matrix:
1.0  0.0  2.0  
2.0  1.0  1.0  
5.0  1.0  0.0  
Accuracy: 0.15384615384615385

3)FV3: Data => TFIDF  => Feature Vector

Confusion matrix:
3.0  0.0  0.0  
3.0  1.0  0.0  
4.0  0.0  2.0  
Accuracy: 0.46153846153846156

### Decision Tree

FV1: Data => NLP => TF==> Feature Vector
Confusion matrix:
2.0  0.0  1.0  
1.0  2.0  1.0  
3.0  0.0  3.0  
Accuracy: 0.5384615384615384

FV2: Data => NLP => TFIDF => Feature Vector 

Confusion matrix:
1.0  1.0  1.0  
4.0  0.0  0.0  
3.0  0.0  3.0  
Accuracy: 0.3076923076923077

FV3: Data => TFIDF  => Feature Vector

Confusion matrix:
0.0  0.0  3.0  
1.0  1.0  2.0  
1.0  2.0  3.0  
Accuracy: 0.3076923076923077


a.Using two datasets 

1)Your own data
2)Yahoo! Answer data 

(The training data contains 2,698 questions, already labeled with one of the following 7 categories. The test datacontains 1,874 questions that are unlabeled). 

Questions into one of the following 7 categories:

1)Business&Finance
2)Computers&Internet
3)Entertainment&Music
4)Family&Relationships
5)Education&Reference
6)Health
7)Science&Mathematics

b.Report on the results on clustering your questions/answers datasets:  K-Means vs LDA 

### K-Means 

### Train Dataset: 

![6](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Yahoo_Kmeans_Train.JPG)

### Test DataSet:

![7](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Yahoo_Kmeans_Test.JPG)

### LDA : 

### Training Dataset a : 

![8](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Yahoo_LDA_Train1.JPG) 1: 

### Training Dataset b : 

![9](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Yahoo_LDA_Train2.JPG)

### Test Dataset : 

![10](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Yahoo_LDA_Test.JPG)

c.Report on the results on the different Feature Vectors used in classification on your questions/answers datasets

### 1)FV1: Data => NLP => TF==> Feature Vector 

### Naive Bayes 
### Training Dataset Feature Vector

![11](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Yahoo_NB_TF_QFV.JPG)

### Test Dataset Feature Vector

![12](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Yahoo_NB_TF_AFV.JPG)

### Naive Bayes Result for Model built with Train Data set and prediction for test data set

![13](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Yahoo_NB_TF_Result.JPG)

### Random Forest 

### Training Dataset Feature Vector

![14](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Yahoo_RF_TF_QFV.JPG)


### Test Dataset Feature Vector

![15](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Yahoo_RF_TF_AFV.JPG)


### Random Forest Result for Model built with Train Data set and prediction for test data set

![16](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Yahoo_RF_TF_Result.JPG)

### Decision Tree

### Training Dataset Feature Vector

![17](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Yahoo_DT_TF_QFV.JPG)



### Test Dataset Feature Vector
![18](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Yahoo_DT_TF_AFV.JPG)


### Decision Tree  Result for Model built with Train Data set and prediction for test data set

![19](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Yahoo_DT_TF_Result.JPG)

### 2)FV2: Data => NLP => TFIDF => Feature Vector 

### Random Forest 

### Training Dataset Feature Vector

![20](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Yahoo_RF_NLP_TFIDF_QFV.JPG)

### Test Dataset Feature Vector

![21](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Yahoo_RF_NLP_TFIDF_AFV.JPG)

### Random Forest  Result for Model built with Train Data set and prediction for test data set

![22](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Yahoo_RF_NLP_TFIDF_Result.JPG)

### Naïve Bayes

### Training Dataset Feature Vector

![23](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Yahoo_NB_NLP_TFIDF_QFV.JPG)

### Test Dataset Feature Vector

![24](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Yahoo_NB_NLP_TFIDF_AFV.JPG)

### Naive Bayes  Result for Model built with Train Data set and prediction for test data set 

![25](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Yahoo_RF_NLP_TFIDF_Result.JPG)

### Decision Tree

### Training Dataset Feature Vector

![26](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Yahoo_DT_NLP_TFIDF_QFV.JPG)

### Test Dataset Feature Vector

![27](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Yahoo_DT_NLP_TFIDF_AFV.JPG)

### Decision Tree  Result for Model built with Train Data set and prediction for test data set

![28](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Yahoo_DT_NLP_TFIDF_Result.JPG)

### 3)FV3: Data => TFIDF  => Feature Vector

### Random Forest 

### Training Dataset Feature Vector

![29](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Yahoo_RF_TFIDF_QFV.JPG)

### Test Dataset Feature Vector

![30](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Yahoo_RF_TFIDF_AFV.JPG)

### Random Forest  Result for Model built with Train Data set and prediction for test data set

![31](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Yahoo_RF_TFIDF_Result.JPG)

### Naïve Bayes 


### Training Dataset Feature Vector

![32](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Yahoo_NB_TFIDF_QFV.JPG)

### Test Dataset Feature Vector

![33](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Yahoo_NB_TFIDF_AFV.JPG)

### Naive Bayes  Result for Model built with Train Data set and prediction for test data set

![34](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Yahoo_NB_TFIDF_Result.JPG)

### Decision Tree

### Training Dataset Feature Vector

![37](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Yahoo_DT_TFIDF_QFV.JPG)

### Test Dataset Feature Vector

![38](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Yahoo_DT_TFIDF_AFV.JPG)

### Decision Tree  Result for Model built with Train Data set and prediction for test data set

![39](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab5/Documentation/Yahoo_DT_TFIDF_Result.JPG)



### Report your insights on each of the task.

### The Data -> NLP ->TFIDF feature vector for both model and test data set has more accurate results than the other feature vectors.

### Q & A System

### Q1

![q1](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab4/Documentation/Q1.JPG)

### A1

![A1](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab4/Documentation/A1.JPG)

### Q2

![q2](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab4/Documentation/Q2.JPG)

### A2

![A2](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab4/Documentation/A2.JPG)

### Q3

![q3](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab4/Documentation/Q3.JPG)

### A3

![A3](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab4/Documentation/A3.JPG)
