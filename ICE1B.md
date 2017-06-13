
**Name:Yalamanchili Sowmya**

**Class ID:30**


**Nat­ur­al Lan­guage Pro­cessing**

***


“Nat­ur­al Lan­guage Pro­cessing" is a field that cov­ers com­puter un­der­stand­ing and ma­nip­u­la­tion of hu­man lan­guage, and it’s ripe with pos­sib­il­it­ies for news­gath­er­ing.NLP is a way for computers to analyze, understand, and derive meaning from human language in a smart and useful way. By utilizing NLP, developers can organize and structure knowledge to perform various tasks.NLP is characterized as a hard problem in computer science. Human language is rarely precise, or plainly spoken. To understand human language is to understand not only the words, but the concepts and how they’re linked together to create meaning. Despite language being one of the easiest things for humans to learn, the ambiguity of language is what makes natural language processing a difficult problem for computers to master.


**Open Source NLP Libraries**


***

**Apache OpenNLP**: a machine learning toolkit that provides tokenizers, sentence segmentation, part-of-speech tagging, named entity extraction, chunking, parsing, coreference resolution, and more.

**Natural Language Toolkit (NLTK)**: a Python library that provides modules for processing text, classifying, tokenizing, stemming, tagging, parsing, and more.

**Standford NLP**: a suite of NLP tools that provide part-of-speech tagging, the named entity recognizer, coreference resolutionsystem, sentiment analysis, and more.

**MALLET**: a Java package that provides Latent Dirichlet Allocation, document classification, clustering, topic modeling, information extraction, and more.



**Operations of NLP:**


***

a.Sentence detection/Tokenization
 
b.Lemmatization 

c.POS tagging/Chunking 

d.Parsing 

e.Name Entity Recognition 

f.Co-reference Resolution 



**Sentence detection/Tokenization**

***


Detecting token and sentence boundaries is an important preprocessing step in natural language processing.Sentence detection includes identifying the sentence in the text based on some criteria.Tokenization is the process of demarcating and possibly classifying sections of a string of input characters. The resulting tokens are then passed on to some other form of processing. The process can be considered a sub-task of parsing input.

Example: I saw a girl

Tokens:
I
saw
a
girl



**Lemmatization**

***


It is the process of grouping together the inflected forms of a word so they can be analysed as a single item, identified by the word's lemma, or dictionary form.Lemmatisation is closely related to stemming. The difference is that a stemmer operates on a single word without knowledge of the context, and therefore cannot discriminate between words which have different meanings depending on part of speech. However, stemmers are typically easier to implement and run faster.

Example:High fuel prices existing in the city.

After Lemma:High fuel price exist in the city.

                                          

**POS tagging/Chunking**

***


A Part-Of-Speech Tagger (POS Tagger) is a piece of software that reads text in some language and assigns parts of speech to each word (and other token), such as noun, verb, adjective, etc., although generally computational applications use more fine-grained POS tags like 'noun-plural'.

Example:I saw a girl

Output:
I:PRP
saw:V
a:DT
girl:NN
 
                                            

**Parsing**

***


Parsing or syntax analysis or syntactic analysis is the process of analysing a string of symbols, either in natural language or in computer languages, conforming to the rules of a formal grammar.A parse tree or parsing tree[1] or derivation tree or concrete syntax tree is an ordered, rooted tree that represents the syntactic structure of a string according to some context-free grammar. The term parse tree itself is used primarily in computational linguistics.

Each node in the tree is either a root node, a branch node, or a leaf node.[2] A root node is a node that doesn't have any branches on top of it. Within a sentence, there is only ever one root node. A branch node is a mother node that connects to two or more daughter nodes. A leaf node, however, is a terminal node that does not dominate other nodes in the tree.The leaves are the lexical tokens of the sentence. 

                                             

**Name Entity Recognition**

***


Named-entity recognition (NER) (also known as entity identification, entity chunking and entity extraction) is a subtask of information extraction that seeks to locate and classify named entities in text into pre-defined categories such as the names of persons, organizations, locations, expressions of times, quantities, monetary values, percentages, etc.

Example:Jim bought 300 shares of Acme Corp. in 2006.

Output:[Jim]Person bought 300 shares of [Acme Corp.]Organization in [2006]Time.

                                           

**Co-reference Resolution**

***


Coreference resolution is the task of finding all expressions that refer to the same entity in a text. It is an important step for a lot of higher level NLP tasks that involve natural language understanding such as document summarization, question answering, and information extraction. 
                                              
Example:The girl plucked the rose because it was beautiful.

Output:rose--it

