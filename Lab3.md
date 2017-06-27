Lab 3 Assignment:

1.In Class Question
Generate the output (changes or transformations in the data) manually when the following tasks are applied on the input text. Show your output in details.

Input: 

Doc#1: The dog saw John in the park

Doc#2: The little bear saw the fine fat trout in the rocky brook.

Doc#3: The dog started chasing John.

Doc#4: The little bear caught a fish in the rocky brook.

Tasks:

a.Find out the top TF-IDF words for the above input.

+ (fine,0.9162907318741551)
+ (started,0.9162907318741551)
+ (park,0.9162907318741551)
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

b.Find out the top TF-IDF words for the lemmatized input

* (fine,0.9162907318741551)
* (park,0.9162907318741551)
 (fat,0.9162907318741551)
 (catch,0.9162907318741551)
 (fish,0.9162907318741551)
 (chase,0.9162907318741551)
 (start,0.9162907318741551)
 (a,0.9162907318741551)
 (trout,0.9162907318741551)
 (see,0.5108256237659907)
 (rocky,0.5108256237659907)
 (little,0.5108256237659907)
 (brook,0.5108256237659907)
 (John,0.5108256237659907)
 (bear,0.5108256237659907)
 (dog,0.5108256237659907)
 (.,0.22314355131420976)
 (in,0.22314355131420976)
 (the,0.0)

c.Find out the top TF-IDF words for the n-gram based input.


Draw Map-Reduce Diagram for the TF-IDF and W2V (similar to Lab2)

2.In Class Question

Write a simple spark program to read a dataset and find the W2V Synonyms for the Top TF-IDF Words

a.Try without NLP

b.Try with Lemmatization

c.Try with NGrams 
Compare the results from (a) , (b) and (c) 

3.Take home Question

Create a simple question answering system as an extension of the dataset and tasks done in (2). Continuation from Tutorial 2. Question Answering system should be able to enrich the questions and answers based TF-IDF, W2V and N-Gram approaches. Use the diagram to guide you