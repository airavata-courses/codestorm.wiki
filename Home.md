# **Team - CodeStorm**

# **Introduction**

### **Welcome to Codestorm wiki!**

## **Getting Started**

## **1. User Management** 
User is authenticated using JWT token.
User Management runs on port 8085.

## **Pre-requisites:**
1. Java 
AVA_HOME environment variable needs to be set to the JAVA installation directory. Refer: https://www.java.com/en/download/

### **Starting Microservices**
1. mvn clean install
2. mvn spring-boot:run


## **2. Session Management** 
Session Management is used for tracking user activities.
Session Management runs on port 8089.

## **Pre-requisites:**
1. Java 
AVA_HOME environment variable needs to be set to the JAVA installation directory. Refer: https://www.java.com/en/download/

### **Starting Microservices**
1. mvn clean install
2. mvn spring-boot:run



## **3. Data Retrieval** 
Data Retrieval is used for fetching data.
Data Retrieval runs on port 7000.

## **Pre-requisites:**
1. python3 or higher
2. pip3 or higher
3. Install Docker https://docs.docker.com/install/
4. Install Docker confluent-kafka 
   https://docs.confluent.io/current/quickstart/ce-docker-quickstart.html#ce-docker-quickstart
   Follow the steps listed on the website.

## **Install required libraries**
1. Linux or mac: pip3.7 install -r requirements.txt
2. Windows: pip3 install -r requirements.txt

### **Starting Micro-service**
1. Navigate to Data Retrieval
2. python3 app.py


## **3. Model Execution** 
Model Execution is used to process the fetched data.
Model Execution runs on port 7500.

## **Pre-requisites:**
1. python3 or higher
2. pip3 or higher
3. Install Docker https://docs.docker.com/install/
4. Install Docker confluent-kafka 
   https://docs.confluent.io/current/quickstart/ce-docker-quickstart.html#ce-docker-quickstart
   Follow the steps listed on the website.

## **Install required libraries**
1. Linux or mac: pip3.7 install -r requirements.txt
2. Windows: pip3 install -r requirements.txt

### **Starting Micro-service**
1. Navigate to Model Execution
2. python3 app.py


## **4. Post Processing** 
Post Processing displays the Model Execution result.
Post Processing runs on port 5500.

## **Pre-requisites:**
1. python3 or higher
2. pip3 or higher
3. Install Docker https://docs.docker.com/install/
4. Install Docker confluent-kafka 
   https://docs.confluent.io/current/quickstart/ce-docker-quickstart.html#ce-docker-quickstart
   Follow the steps listed on the website.

## **Install required libraries**
1. Linux or mac: pip3.7 install -r requirements.txt
2. Windows: pip3 install -r requirements.txt

### **Starting Micro-service**
1. Navigate to Post Processing
2. python3 app.py

### **Steps to run the Project**
1. 



