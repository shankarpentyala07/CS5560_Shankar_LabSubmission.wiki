Conduct and compare the following Classification Algorithms using different feature vectors (FV1, FV2, FV3)

### Naïve Bayes 
### FV1: Data => NLP => TF==> Feature Vector 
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

3)FV3: Data => TFIDF  => Feature Vector
Confusion matrix:
3.0  0.0  0.0  
4.0  0.0  0.0  
6.0  0.0  0.0  
Accuracy: 0.23076923076923078

1)Random Forest 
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

3)Decision Tree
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
