## #Input: 

The dog saw John in the park

The little bear saw the fine fat trout in the rocky brook.

## #Spark Tasks:

a.Map vs FlatMap

Map Output
{("The","dog","saw","John","in","the","park"),("The","little","bear","saw","the","fine","fat","trout","in","the","rocky","brook.")}


flatMap output : 
{"The","dog","saw","John","in","the","park","The","little","bear","saw","the","fine","fat","trout","in","the","rocky","brook."}

b.Map Reduce

Here I have counted the length of frequency of words

![lab](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab2/Documentation/Lab2Task12.jpeg)



c.Group by Starting Letter (Draw diagram how the spark methods used changes the data similar wordcount diagram as shown below)

![task13](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab2/Documentation/Lab2Task13.jpeg)

## #Write a simple spark program to read a dataset and group each word by the starting letter of its lemmatized word (in this exercise, we assume case-not-sensitive).

Call the function F from a Spark Transformation function

![Task21](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab2/Documentation/Task2Lab21.JPG)

Write a function Fin Java using CoreNLP to extract Lemmatized Words

![Task22Lab2](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab2/Documentation/Task2Lab22.JPG)

output : 

![Task23LAb2](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab2/Documentation/Task2Lab2.JPG)

## #Create a simple question answering system as an extension of the dataset and tasks done in (2). Continuation from Tutorial 1B. Make sure to use at least two Spark Transformations and two Spark Actions.

Calling ner function form map Transformation

![Task31Lab2](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab2/Documentation/Task31Lab2.JPG)

Extracting ner entities by using core NLP 

![Task32Lab2](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab2/Documentation/Task32Lab2.JPG)

Question & Answering logic using spark filter action

![Task33Lab2](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab2/Documentation/Task33Lab2.JPG)

Question & Answering User Interaction:

![1](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab2/Documentation/Q%26A1.JPG)

![2](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab2/Documentation/Q%26A2.JPG)

![3](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab2/Documentation/Q%26A3.JPG)

![4](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab2/Documentation/Q%26A4.JPG)

![5](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab2/Documentation/Q%26A5.JPG)

![6](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab2/Documentation/Q%26A6.JPG)

![7](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab2/Documentation/Q%26A7.JPG)