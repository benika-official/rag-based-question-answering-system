# Retrieval-Augmented Question Answering System Using LLMs

## About the Project

This project focuses on developing a document-based Question Answering System using Retrieval-Augmented Generation (RAG) and Large Language Models (LLMs).

The main idea behind this project is to make it easier for users to find information from their own documents without having to read through entire files manually. Users will be able to upload PDF or TXT documents and ask questions related to their content. The system will retrieve relevant information from the uploaded documents and use an LLM to generate meaningful answers based on the retrieved content.

The system will also provide references to the source documents so that users can understand where the answers come from.

This project is being developed as part of my college academic work, with the aim of understanding and applying concepts related to Artificial Intelligence, Natural Language Processing, document processing, and Large Language Models.

## Problem Statement

Reading and searching through lengthy documents to find specific information can be time-consuming. Traditional keyword-based searching may also fail to provide useful results when users ask questions in natural language.

This project aims to address these challenges by combining document retrieval techniques with Large Language Models to provide relevant, context-based answers from uploaded documents.

## Project Objectives

- Develop a system that allows users to upload PDF and TXT documents.
- Extract and process text from uploaded documents.
- Store document information and embeddings in a PostgreSQL database using pgvector.
- Implement hybrid retrieval by combining semantic search and exact keyword search.
- Integrate a Large Language Model to generate answers using the retrieved information.
- Provide source references along with generated answers.
- Develop a simple and user-friendly web interface.
- Evaluate the system using a set of self-created questions and analyze the results.

## Key Features

The planned features of the project include:

- **Document Upload:** Upload PDF and TXT files for processing.
- **Text Extraction:** Extract readable text from uploaded documents.
- **Document Processing:** Split extracted text into smaller chunks for efficient retrieval.
- **Semantic Search:** Retrieve information based on the meaning and context of user questions.
- **Keyword Search:** Identify relevant information using exact keyword matching.
- **Hybrid Retrieval:** Combine semantic and keyword-based search to improve the relevance of retrieved information.
- **AI-Powered Answers:** Generate context-aware answers using the Gemini API.
- **Source References:** Display relevant document sources to help users verify the generated answers.
- **User Authentication:** Provide a login facility for users.
- **Caching:** Use caching to improve response efficiency and reduce repeated processing.

## How the System Works

The planned system follows this general workflow:

1. The user uploads a PDF or TXT document through the web interface.
2. The system extracts the text from the uploaded document.
3. The extracted content is divided into smaller text chunks.
4. Embeddings are generated for the text chunks using Sentence-Transformers.
5. The processed information and embeddings are stored in PostgreSQL using pgvector.
6. When a user asks a question, the system performs semantic and keyword-based retrieval to identify relevant content.
7. The retrieved information is passed as context to the Gemini API.
8. The LLM generates an answer based on the retrieved content.
9. The system displays the generated answer along with relevant source references.

## Technology Stack

The following technologies and tools are planned for the development of this project.

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| FastAPI | Backend development and API handling |
| LangChain | LLM integration and document processing |
| Sentence-Transformers | Generating text embeddings |
| PostgreSQL | Database management |
| pgvector | Storing and searching vector embeddings |
| Gemini API | Generating answers using an LLM |
| HTML | Web page structure |
| CSS | Web page styling |
| JavaScript | Frontend interactivity |
| Pandas | Data handling and analysis |
| Matplotlib | Data visualization |
| Excel / Power BI | Evaluation and result analysis |
| Docker | Application containerization |
| Google Cloud | Planned deployment platform |
| Git & GitHub | Version control and project management |

## Evaluation and Testing

The system will be evaluated using approximately 30–50 self-created questions based on the uploaded documents.

The generated answers will be compared with the relevant information available in the original documents. The results will be recorded and analyzed to identify incorrect answers, missing information, and areas where retrieval can be improved.

Excel and Power BI will be used for organizing and analyzing the evaluation results.

## Project Status

**Currently in development.**

The project is being developed as part of my college academic work. The implementation, testing, evaluation, and deployment activities are planned as part of the project.

## Future Scope

Some possible areas for further improvement include:

- Supporting additional document formats.
- Improving the relevance of retrieved information.
- Enhancing the user interface and overall user experience.
- Improving response efficiency through caching.
- Expanding the system to handle larger document collections.

## Learning Outcomes

Through this project, I aim to gain practical experience in:

- Working with Large Language Models and Generative AI.
- Understanding Retrieval-Augmented Generation (RAG).
- Building backend applications using Python and FastAPI.
- Working with PostgreSQL and vector databases.
- Understanding semantic search and hybrid retrieval.
- Integrating external LLM APIs.
- Developing and testing a complete web-based application.
- Using Git and GitHub for project development and version control.

## Author

**Benika**

Bachelor of Computer Applications (BCA)  
Amrita Vishwa Vidyapeetham

GitHub: [@benika-official](https://github.com/benika-official)

---

This project is part of my learning journey in Artificial Intelligence and software development. I hope to use it to strengthen my understanding of LLM-based applications and build practical solutions using the technologies I learn.

