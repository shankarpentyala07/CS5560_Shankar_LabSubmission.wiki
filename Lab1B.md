# Task 1:

Generate the following NLP tasks for the following sentence manually.

a. Part-of-speech (POS) tagger 
b. Named entity recognizer (NER)
c. Co-reference resolution system

Input : 
The dog saw John in the park

POS tagger:

The - DT,
dog - NN,
saw - VBD,
John - NNP,
in - IN,
park - NN

NER : 

dog - animal,
John - Person,
park - Location

Co-reference resolution system:

[CHAIN1-["The dog" in sentence 1], CHAIN2-["John in the park" in sentence 1], CHAIN3-["the park" in sentence 1]

Input :
The little bear saw the fine fat trout in the rocky brook.

POS tagger:

The -DT,
little -JJ,
bear -NN,
saw -VBD,
fine -JJ,
fat -JJ,
trout -NNS,
in -IN,
rocky -JJ,
brook -NN.


NER:

bear - animal,
trout -fish,
rocky - material
brook - stream of water

Co-reference resolution system:

[CHAIN1-["The little bear" in sentence 1], CHAIN2-["the fine fat trout in the rocky brook" in sentence 1], CHAIN3-["the rocky brook" in sentence 1]]

# Task2

Create a NLP project for the following tasks using CoreNLP.

a. Part-of-speech (POS) tagger
b. Named entity recognizer (NER)
c. Co-reference resolution system 
d. Sentiment Analysis

POS tagger & NER processing console sample output

![posner](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/LabAssignment1B/Documentation/nerandpos.JPG)


Screenshot of Coref of the data set:

![coref](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/LabAssignment1B/Documentation/coref.JPG)

Resulting Sentiment of the data set is negative as shown below:

![sentiment](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/LabAssignment1B/Documentation/sentiment.JPG)

# Task3:

Building Q&A system by making use of core nlp techniques:


DrawBacks:
 

