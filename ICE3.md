## Information Retrieval

Information retrieval (IR) is the activity of obtaining information resources relevant to an information need from a collection of information resources. Searches can be based on full-text or other content-based indexing. Information retrieval is the science of searching for information in a document, searching for documents themselves, and also searching for metadata that describe data, and for databases of texts, images or sounds.

***

## TF-IFD

In information retrieval, tf–idf, short for term frequency–inverse document frequency, is a numerical statistic that is intended to reflect how important a word is to a document in a collection or corpus.[1] It is often used as a weighting factor in information retrieval, text mining, and user modeling. The tf-idf value increases proportionally to the number of times a word appears in the document, but is often offset by the frequency of the word in the corpus, which helps to adjust for the fact that some words appear more frequently in general.


**Term frequency**

The number of times a term occurs in a document is called its term frequency.In the case of the term frequency tf(t,d), the simplest choice is to use the raw count of a term in a document, i.e. the number of times that term t occurs in document d. If we denote the raw count by ft,d, then the simplest tf scheme is tf(t,d) = ft,d. Other possibilities include

*  Boolean "frequencies": tf(t,d) = 1 if t occurs in d and 0 otherwise;
*  term frequency adjusted for document length : ft,d / (number of words in d)
*  logarithmically scaled frequency: tf(t,d) = 1 + log ft,d, or zero if ft,d is zero;
*  augmented frequency, to prevent a bias towards longer documents, e.g. raw frequency divided by the raw frequency of the 
    most occurring term in the document:

    **t f ( t , d ) = 0.5 + 0.5 ⋅ {f t,d /max { f t',d : t ′ ∈ d }  }**


**Inverse document frequency**

The inverse document frequency is a measure of how much information the word provides, that is, whether the term is common or rare across all documents. It is the logarithmically scaled inverse fraction of the documents that contain the word, obtained by dividing the total number of documents by the number of documents containing the term, and then taking the logarithm of that quotient.

**    i d f ( t , D ) = log ⁡ {N | { d ∈ D : t ∈ d } | }**

with

 *  N {\displaystyle N} N: total number of documents in the corpus N = | D | 
 *  { d ∈ D : t ∈ d } : number of documents where the term t {\displaystyle t} t appears (i.e., t f ( t , d ) ≠ 0 . If the 
    term is not in the corpus, this will lead to a division-by-zero. It is therefore common to adjust the denominator to 1 
    + | { d ∈ D : t ∈ d } |  1 + |\{d \in D: t \in d\}|.


**Term frequency–Inverse document frequency**

Then tf–idf is calculated as

    **t f i d f ( t , d , D ) = t f ( t , d ) ⋅ i d f ( t , D ) **

A high weight in tf–idf is reached by a high term frequency (in the given document) and a low document frequency of the term in the whole collection of documents; the weights hence tend to filter out common terms. Since the ratio inside the idf's log function is always greater than or equal to 1, the value of idf (and tf-idf) is greater than or equal to 0. As a term appears in more documents, the ratio inside the logarithm approaches 1, bringing the idf and tf-idf closer to 0.

***

## N-GRAM

In the fields of computational linguistics and probability, an n-gram is a contiguous sequence of n items from a given sequence of text or speech. The items can be phonemes, syllables, letters, words or base pairs according to the application. The n-grams typically are collected from a text or speech corpus. When the items are words, n-grams may also be called shingles.
 An n-gram of size 1 is referred to as a "unigram"; size 2 is a "bigram" (or, less commonly, a "digram"); size 3 is a "trigram". Larger sizes are sometimes referred to by the value of n in modern language, e.g., "four-gram", "five-gram", and so on.

***

## Word2Vec

Word2vec is a group of related models that are used to produce word embeddings. These models are shallow, two-layer neural networks that are trained to reconstruct linguistic contexts of words. Word2vec takes as its input a large corpus of text and produces a vector space, typically of several hundred dimensions, with each unique word in the corpus being assigned a corresponding vector in the space. Word vectors are positioned in the vector space such that words that share common contexts in the corpus are located in close proximity to one another in the space.

