# Task 1:

Generate the following NLP tasks for the following sentence manually.

a. Part-of-speech (POS) tagger 
b. Named entity recognizer (NER)
c. Co-reference resolution system

*Input* : 
The dog saw John in the park

*POS tagger:* 

The - DT,
dog - NN,
saw - VBD,
John - NNP,
in - IN,
park - NN

*NER:*

dog - animal,
John - Person,
park - Location

*Co-reference resolution system:*

No coreference for any word

*Input:*
The little bear saw the fine fat trout in the rocky brook.

*POS tagger:*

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


*NER:*

bear - animal,
trout -fish,
rocky - material
brook - stream of water

*Co-reference resolution system:*

No coreference found

# Task2

Create a NLP project for the following tasks using CoreNLP.

a. Part-of-speech (POS) tagger
b. Named entity recognizer (NER)
c. Co-reference resolution system 
d. Sentiment Analysis

*code for pos & NER & sentiment detection*
![task21](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/LabAssignment1B/Documentation/task2code1nerposcoref.JPG)


*POS tagger & NER processing console sample output*

![posner](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/LabAssignment1B/Documentation/nerandpos.JPG)


*Screenshot of Coref of the data set:*

![coref](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/LabAssignment1B/Documentation/coref.JPG)

*sentiment Analysis*

![sentimenttask2](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/LabAssignment1B/Documentation/sentimenttask2.JPG)


*Resulting Sentiment of the data set is negative as shown below:*

![sentiment](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/LabAssignment1B/Documentation/sentiment.JPG)

# Task3:

Building Q&A system by making use of core nlp techniques:

*Programming language - Java.*

Design - 

*1.Firstly,the raw dataset present in the text file is processed using bufferedreader.*

![readingfile](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/LabAssignment1B/Documentation/rawdataprocessing.JPG)

*2.This rawdata is processed for Name entity recognition one of the core NLP technique and the processed data is stored in the HashMap of the structure HashMap<String,Hashset<String>>,where ner is the key and the values are the data identified under each entity.*

![hashmap](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/LabAssignment1B/Documentation/hashmap.JPG)


*3.The Questions are parsed using the stringtokenizer and each token identified is checked for equality to any of the key in the HashMap.If found then the answer is returned as the values.*

![tokencode](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/LabAssignment1B/Documentation/stringtokenizer.JPG)

*Q&A system example:*

Enter Q to ask questions,Enter BYE to quit

Q

Please go ahead and enter your question

Which organization or franchise conducted the cricket match?

[Kiwis]

Enter Q to ask questions,Enter BYE to quit

Q

Please go ahead and enter your question

what are all the location matches are taking place in between aussies and kiwis?

[Stadium, New, Zealand, Christchurch, Jade, Australia]

Enter Q to ask questions,Enter BYE to quit

Q

Please go ahead and enter your question

who all are the person involved in the matches from both teams?

[Hussey, Sinclair, D, Symonds, G, H, J, K, L, N, Astle, R, Fleming, Chris, Michael, Mills, Glenn, McCullum, Jason, Gillespie, Clarke, Hayden, Tuffey, Brett, Daryl, Kyle, Andrew, Hogg, TuffeyM, Wilson, Marshall, Daniel, Hamish, Brendon, Lee, Adam, Damien, Cairns, Gilchrist, Mike, Craig, Jeff, McGrath, Martyn, Ponting, Vettori, McMillan, Stephen]

Enter Q to ask questions,Enter BYE to quit

BYE

Screenshot of Q&A console:

![console](https://github.com/shankarpentyala07/CS5560_Shankar_LabSubmission/blob/master/LabAssignments/LabAssignment1B/Documentation/Q%26A.JPG)

*DrawBacks:*

1.Did not make use of any other core NLP technique other than NER.

2.This Q&A system does not understand whether a player is New Zealand or Australia

3.Cannot differentiate between the scores of the player and the match scheduled dates.

