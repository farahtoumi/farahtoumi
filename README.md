# Farah Toumi

Research Master's student in Artificial Intelligence and Data Analytics at ISITCom, University of Sousse, Tunisia.

Most of my work is about AI for healthcare, and about one question in particular: how do you make a model you can actually trust? In practice that means medical chatbots that answer from real sources and admit when they can't, multi-agent systems where a doctor keeps the final say, and federated learning so hospitals can train together without sharing patient data.

My Master's thesis will be on retinal OCT for detecting neurodegenerative diseases.

## Projects

| Project | Description | Results |
|---|---|---|
| [medassist-ai](https://github.com/farahtoumi/medassist-ai) | Medical RAG chatbot in French, English and Arabic, built on 16,407 NIH answers, plus a symptom checker explained with SHAP | Recall@5 0.494 and Success@5 0.808 on the TREC 2017 LiveQA-Med judged answers, about twice my first version. 57 tests, CI, Docker |
| [neurotriage-agent](https://github.com/farahtoumi/neurotriage-agent) | Multi-agent triage prototype for brain CT scans and clinical reports. A radiologist validates or corrects every decision | Imaging, text, prioritization and explanation agents, Grad-CAM heatmaps |
| [rafiq-arxiv-bot](https://github.com/farahtoumi/rafiq-arxiv-bot) | Telegram bot that follows new AI papers on arXiv and answers questions about them in three languages | Jina embeddings and a relevance threshold, so it says "I don't know" instead of inventing |
| [learn-ai-learner-profiling](https://github.com/farahtoumi/learn-ai-learner-profiling) | Predicting student performance and building learner profiles | Macro-F1 0.75 in 5-fold CV, against 0.44 for the majority baseline |
| [recommandation-encadrant](https://github.com/farahtoumi/recommandation-encadrant) | Recommends thesis supervisors to students from an OWL ontology, with an explanation for each recommendation | SWRL and Jena rules give the same results for all 8 students; SHACL catches every injected data error |
| [customer-segmentation-online-retail](https://github.com/farahtoumi/customer-segmentation-online-retail) | Segmentation of 4,321 online retail customers | RFM features, hierarchical clustering, K-Means, and Fuzzy C-Means written from scratch |
| [fedlearn-corba](https://github.com/farahtoumi/fedlearn-corba) | Federated breast cancer diagnosis between Java hospitals and a Python aggregator over CORBA | 0.979 accuracy, the same as centralized training, without moving any patient data |

## Awards

- **3rd place, international ranking, Nuit de l'Info 2025.** With team Bolice200_ISITCOM we built Rafiq-AI, a virtual secretary, in one night. The theme was how schools can depend less on Big Tech.
- Certifications: PyTorch, Deep Learning, Python for Data Science, SQL.

Outside of code, I'm president of the Red Crescent and AUF clubs at ISITCom, a member of Enactus, and an election officer with ISIE Tunisia.

## Skills

**Languages**  
<img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python"/> <img src="https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white" alt="Java"/> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black" alt="JavaScript"/> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white" alt="TypeScript"/> <img src="https://img.shields.io/badge/C-A8B9CC?style=flat&logo=c&logoColor=black" alt="C"/> <img src="https://img.shields.io/badge/SQL-336791?style=flat" alt="SQL"/> <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white" alt="HTML5"/> <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white" alt="CSS3"/>

**Machine learning & deep learning**  
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white" alt="PyTorch"/> <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white" alt="scikit-learn"/> <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat&logo=huggingface&logoColor=black" alt="Hugging Face"/> <img src="https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white" alt="Pandas"/> <img src="https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white" alt="NumPy"/> <img src="https://img.shields.io/badge/CNNs-5C2D91?style=flat" alt="CNNs"/> <img src="https://img.shields.io/badge/SHAP-5C2D91?style=flat" alt="SHAP"/> <img src="https://img.shields.io/badge/Grad--CAM-5C2D91?style=flat" alt="Grad-CAM"/> <img src="https://img.shields.io/badge/Random_Forest-5C2D91?style=flat" alt="Random Forest"/> <img src="https://img.shields.io/badge/KMeans-5C2D91?style=flat" alt="KMeans"/> <img src="https://img.shields.io/badge/Naive_Bayes-5C2D91?style=flat" alt="Naive Bayes"/>

**LLMs, RAG & NLP**  
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white" alt="LangChain"/> <img src="https://img.shields.io/badge/Qdrant-DC244C?style=flat" alt="Qdrant"/> <img src="https://img.shields.io/badge/FAISS-0467DF?style=flat" alt="FAISS"/> <img src="https://img.shields.io/badge/BM25_%2B_RRF-444444?style=flat" alt="BM25 + RRF"/> <img src="https://img.shields.io/badge/Ollama-000000?style=flat&logo=ollama&logoColor=white" alt="Ollama"/> <img src="https://img.shields.io/badge/Groq-F55036?style=flat" alt="Groq"/> <img src="https://img.shields.io/badge/NER_annotation_(BIO)-444444?style=flat" alt="NER annotation (BIO)"/> <img src="https://img.shields.io/badge/Cohen's_kappa-444444?style=flat" alt="Cohen's kappa"/>

**Federated & distributed systems**  
<img src="https://img.shields.io/badge/FedAvg-0E8A16?style=flat" alt="FedAvg"/> <img src="https://img.shields.io/badge/CORBA-0E8A16?style=flat" alt="CORBA"/> <img src="https://img.shields.io/badge/omniORB-0E8A16?style=flat" alt="omniORB"/>

**Web development**  
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white" alt="FastAPI"/> <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white" alt="Streamlit"/> <img src="https://img.shields.io/badge/Angular-DD0031?style=flat&logo=angular&logoColor=white" alt="Angular"/> <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white" alt="Spring Boot"/> <img src="https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=white" alt="React"/> <img src="https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white" alt="Node.js"/> <img src="https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white" alt="Express"/> <img src="https://img.shields.io/badge/WebSocket-444444?style=flat" alt="WebSocket"/> <img src="https://img.shields.io/badge/JWT-000000?style=flat&logo=jsonwebtokens&logoColor=white" alt="JWT"/>

**Databases**  
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white" alt="MySQL"/> <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=flat" alt="SQL Server"/>

**Tools**  
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white" alt="Docker"/> <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white" alt="GitHub Actions"/> <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white" alt="pytest"/> <img src="https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white" alt="Git"/> <img src="https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black" alt="Linux"/> <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white" alt="Jupyter"/> <img src="https://img.shields.io/badge/Google_Colab-F9AB00?style=flat&logo=googlecolab&logoColor=black" alt="Google Colab"/>

## Contact

[LinkedIn](https://www.linkedin.com/in/farah-toumi-ia). I'm looking for a Master's thesis internship in AI for health in 2027.
