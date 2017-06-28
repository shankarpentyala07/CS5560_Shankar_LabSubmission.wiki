### Lab 3 Assignment:

1.In Class Question
Generate the output (changes or transformations in the data) manually when the following tasks are applied on the input text. Show your output in details.

### Input: 

### Doc#1: The dog saw John in the park

### Doc#2: The little bear saw the fine fat trout in the rocky brook.

### Doc#3: The dog started chasing John.

### Doc#4: The little bear caught a fish in the rocky brook.

Tasks:

### a.Find out the top TF-IDF words for the above input.

* (fine,0.9162907318741551)
* (started,0.9162907318741551)
* (park,0.9162907318741551)
* (John.,0.9162907318741551)
* (fat,0.9162907318741551)
* (caught,0.9162907318741551)
* (chasing,0.9162907318741551)
* (fish,0.9162907318741551)
* (a,0.9162907318741551)
* (trout,0.9162907318741551)
* (John,0.9162907318741551)
* (rocky,0.5108256237659907)
* (little,0.5108256237659907)
* (saw,0.5108256237659907)
* (brook.,0.5108256237659907)
* (bear,0.5108256237659907)
* (dog,0.5108256237659907)
* (in,0.22314355131420976)
* (the,0.22314355131420976)
* (The,0.0)

### b.Find out the top TF-IDF words for the lemmatized input

* (fine,0.9162907318741551)
* (park,0.9162907318741551)
* (fat,0.9162907318741551)
* (catch,0.9162907318741551)
* (fish,0.9162907318741551)
* (chase,0.9162907318741551)
* (start,0.9162907318741551)
* (a,0.9162907318741551)
* (trout,0.9162907318741551)
* (see,0.5108256237659907)
* (rocky,0.5108256237659907)
* (little,0.5108256237659907)
* (brook,0.5108256237659907)
* (John,0.5108256237659907)
* (bear,0.5108256237659907)
* (dog,0.5108256237659907)
* (in,0.22314355131420976)
* (the,0.0)

### c.Find out the top TF-IDF words for the n-gram based input.

* (fat trout,0.9162907318741551)
* (caught a,0.9162907318741551)
* (bear caught,0.9162907318741551)
* (fine fat,0.9162907318741551)
* (the park,0.9162907318741551)
* (the fine,0.9162907318741551)
* (dog saw,0.9162907318741551)
* (trout in,0.9162907318741551)
* (saw the,0.9162907318741551)
* (bear saw,0.9162907318741551)
* (started chasing,0.9162907318741551)
* (a fish,0.9162907318741551)
* (John in,0.9162907318741551)
* (fish in,0.9162907318741551)
* (saw John,0.9162907318741551)
* (dog started,0.9162907318741551)
* (chasing John.,0.9162907318741551)
* (The dog,0.5108256237659907)
* (the rocky,0.5108256237659907)
* (rocky brook.,0.5108256237659907)

Draw Map-Reduce Diagram for the TF-IDF and W2V (similar to Lab2)

*TF-IDF

 ![mr1](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab3/Documentation/MR1.jpeg)


*W2V
 
![mr2](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab3/Documentation/MR2.jpeg)


2.In Class Question

### Write a simple spark program to read a dataset and find the W2V Synonyms for the Top TF-IDF Words

### For Task2,I have extracted only the top 4 TF-IDF words and applied w2v to get 2 synonyms for each word


### a.Try without NLP

![2_1](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab3/Documentation/Task2_1.JPG)

Synonyms for : caught
* bat 8.892976439981556E-4
* Wilson 8.418902373604468E-4

Synonyms for : Zealand
* he 8.89856837528075E-4
* batsmen. 8.748549087219365E-4

Synonyms for : final
* 41st 7.774120465481395E-4
* of 7.401676544272775E-4

Synonyms for : balls
* Ricky 0.001006537883651947
* tempo. 8.329534256350477E-4

* Output
![2_2](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab3/Documentation/Task2_1_output.JPG)

### b.Try with Lemmatization

![2_3](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab3/Documentation/Task2_2.JPG)

Synonyms for : add
* Christchurch 7.098178672006823E-4
* any 6.625702802672622E-4

Synonyms for : wicket
* series, 8.894026090080249E-4
* Daryl 6.983556168429834E-4

Synonyms for : six
* leg 9.353311320331231E-4
* time 9.161207129391616E-4

Synonyms for : final
* 41st 7.774120465481395E-4
* of 7.401676544272775E-4

* Output

![2_4](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab3/Documentation/Task2_2_output.JPG)

### c.Try with NGrams 
 * Ngram filtering phase
![2_5](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab3/Documentation/Task2_3_1.JPG)

* W2v phase for NGram

![2_6](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab3/Documentation/Task2_3_2.JPG)

Synonyms for : New Zealand
* by Hamish 7.477085739495303E-4
* hitting 10 7.174222302093503E-4

Synonyms for : in the
* provided the 8.32899605171566E-4
* their decline 7.846652557382987E-4

Synonyms for : the final
* Ponting cleared 9.915013633335034E-4
* for the 9.78264795404179E-4

Synonyms for : was run
* Wilson, C 0.0010684596467676417
* overs international, 7.57335776437614E-4

* Output:

![2_8](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab3/Documentation/Task2_3_output.JPG)


### Create a simple question answering system as an extension of the dataset and tasks done in (2). Continuation from 
### Tutorial 2. Question Answering system should be able to enrich the questions and answers based TF-IDF, W2V and N-Gram 
### approaches. Use the diagram to guide you

* Question  1

![Task3_1](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab3/Documentation/Matchesconducted.JPG)

* Answer 1

![Task3_2](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab3/Documentation/matchesanswer.JPG)

* Question 2

![abc](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab3/Documentation/organizationques.JPG)

* Answer 2

![a1](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab3/Documentation/organizationans.JPG)

* Question 3

![i1](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab3/Documentation/personsquestion.JPG)

* Answer 3

![i2](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab3/Documentation/personanswers.JPG)

* Question 4

![i3](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab3/Documentation/Significantwordsques.JPG)

* Answer 4

![i5](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/Lab3/Documentation/Significantwords.JPG)


