# nlp-TFIDF
TF-IDF (Term Frequency–Inverse Document Frequency) is a feature extraction technique in Natural Language Processing that measures the importance of a word in a document relative to a collection of documents. It is widely used in text mining and information retrieval.
# NLP TF-IDF using Scikit-learn

## Overview

TF-IDF (Term Frequency–Inverse Document Frequency) is a feature extraction technique used in Natural Language Processing (NLP). It measures the importance of a word in a document relative to a collection of documents. Frequently occurring words within a document receive higher scores, while common words across multiple documents receive lower scores.

## Objective

To implement TF-IDF using Python and the Scikit-learn library and analyze the importance of words in multiple text documents.

## Tools and Libraries

* Python
* Scikit-learn
* Pandas
* Google Colab

## Dataset

A collection of sample text documents related to Natural Language Processing and Machine Learning.

## Implementation Steps

1. Import the required libraries.
2. Create sample text documents.
3. Initialize the `TfidfVectorizer`.
4. Fit and transform the documents into a TF-IDF matrix.
5. Display the extracted features.
6. Convert the TF-IDF matrix into a Pandas DataFrame.
7. Analyze the TF-IDF scores for each word.

## Sample Output

| Document   | Example TF-IDF Features       |
| ---------- | ----------------------------- |
| Document 1 | natural, language, processing |
| Document 2 | machine, learning, artificial |
| Document 3 | tf-idf, feature, extraction   |
| Document 4 | python, projects, processing  |

## Applications

* Search Engines
* Information Retrieval
* Text Classification
* Document Similarity
* Recommendation Systems
* Keyword Extraction

## Conclusion

The TF-IDF model was successfully implemented using Scikit-learn. The experiment demonstrated how TF-IDF assigns importance to words based on their frequency within a document and across multiple documents, making it an essential technique for feature extraction in NLP applications.
