# DocumentSimilarityResearch

A Java console application that computes similarity scores between two text documents using simple NLP-inspired methods.

## 🏗️ Tech Stack

- **Java 8+** – core programming language  
- **Maven** (if you choose to add `pom.xml`) – for building and dependency management  
- **JUnit** (optional) – for unit testing  
- **Java Collections & Streams API** – for data processing  
- **Apache Commons Lang** (optional) – e.g., for `StringUtils` and Levenshtein distance  
- **Console-based I/O** – for user interaction

## 📁 Project Structure

DocumentSimilarityResearch/
├── src/
│   └── main/
│       └── java/
│           └── documentsimilarity/
│               ├── Document.java
│               ├── DocumentComparator.java
│               └── Main.java
└── README.md

- `Document.java`: holds text data and processes tokens  
- `DocumentComparator.java`: maps word frequencies and computes similarity  
- `Main.java`: console interface to input documents and display results  

## 🚀 Supported Similarity Algorithms

- **Cosine Similarity** (based on term-frequency vector representation)  
- **Levenshtein Distance** (optional fallback via Apache Commons)  [oai_citation:0‡stackoverflow.com](https://stackoverflow.com/questions/2325588/text-similarity-algorithm?utm_source=chatgpt.com)

## 🧪 How to Run

Run in Apache tomcat server

uture Enhancements
	•	Pre-processing: stopword removal, text normalization
	•	TF‑IDF weighting for improved similarity scoring
	•	Integration with Apache Lucene or OpenNLP for tokenization/stemming
	•	Unit tests using JUnit
	•	Optional GUI or web front‑end (could be Spring Boot in the future)

👤 Author

Htet Aung Naing
📍 Mississauga, ON, Canada
📧 hanmaple92@gmail.com
🔗 GitHub: github.com/htet‑25

