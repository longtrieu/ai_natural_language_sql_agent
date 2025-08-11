# IBM RAG and Agentic AI Professional Certificate - Course Materials

This GitHub repository contains the lab exercises, experiments, and assignments for the [IBM RAG and Agentic AI Professional Certificate](https://www.coursera.org/professional-certificates/ibm-rag-and-agentic-ai) course.

### Setting up your development environment

Set up a Python virtual environment

```  bash
pip install virtualenv
virtualenv my_env # create a virtual environment named my_env
source my_env/bin/activate # activate my_env
```

Install libraries

``` bash
python3.11 -m pip install ibm-watsonx-ai==1.0.4 \
ibm-watson-machine-learning==1.0.357 \
langchain==0.2.1 \
langchain-ibm==0.1.7 \
langchain-experimental==0.0.59 \
mysql-connector-python==8.4.0
```

Connect to MySQL CLI and create database

``` bash
SOURCE chinook-mysql.sql;
```

Run

``` bash
# LLM Agent
python3 llm_agent.py

# SQL Agent
python3 sql_agent.py
```

Deactivate virtual environment

``` bash
deactivate
```
