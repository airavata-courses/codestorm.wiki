# **Team - CodeStorm**

# **Introduction**

### **Welcome to Codestorm wiki!**

## **Getting Started**

## **1. API Gateway** 
All calls from client to microservices are rendered by API Gateway.
Runs on Port 4000

## **Pre-requisites:**
1. Node JS 
2. Express JS

### **Starting API Gateway**
1. npm run start


## **2. User Management** 
User is authenticated using JWT token.
User Management runs on port 8085.

## **Pre-requisites:**
1. Java 
AVA_HOME environment variable needs to be set to the JAVA installation directory. Refer: https://www.java.com/en/download/

### **Starting Microservices**
1. mvn clean install
2. mvn spring-boot:run


## **3. Session Management** 
Session Management is used for tracking user activities.
Session Management runs on port 8089.

## **Pre-requisites:**
1. Java 
AVA_HOME environment variable needs to be set to the JAVA installation directory. Refer: https://www.java.com/en/download/

### **Starting Microservices**
1. mvn clean install
2. mvn spring-boot:run



## **4. Data Retrieval** 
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


## **5. Model Execution** 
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


## **6. Post Processing** 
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
1. Pull the entire code base from the master branch.
2. Set up React and Node JS
3. Run all the servers.
4. Run the following command to install all the dependencies
   npm install 
5. Run the following command to start the server
   npm start
6. Register as a User
7. Login using the Credentials
8. Click on the Man icon on top right
9. Click on the Data Retrieval
10. Click on the Model Execution
11. Click on Post Processing
12. P.S : Model Execution and Post Processing sometimes work & sometimes don't due to the issue from Kafka Production and Consumption not being performed properly but all microservices run properly when run independently.


