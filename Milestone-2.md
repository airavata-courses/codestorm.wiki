## Deploying the project on Cloud

## Tasks Accomplished:
1. Dockerized each microservices.
2. Created Kubernetes cluser.
3. Jenkins CI/CD for deployment of Docker Containers.
4. Load testing using JMeters.

## Flow:
1. Commit to dockerized-flask-node.
2. Jenkin triggers build.
3. Image is pushed on Docker hub.
4. Build pods from the image. 

## You can access the project at: 
http://149.165.170.97:30007/login

## Dockerhub Repositoy:
```
 codestorm2020
```

## Kubernetes
* There is 1 master node and 3 slave nodes.
* Master Node: 149.165.170.97
* Node1 : 149.165.170.33
* Node2 : 149.165.170.83
* Node3 : 149.165.170.173
* [Kubernetes Setup](https://github.com/airavata-courses/codestorm/wiki/Kubernetes-Setup)

## Jenkins instance:
* Git Webhook has been implemented and build is triggered on commit to [dockerize-flask-node branch](https://github.com/airavata-courses/codestorm/tree/dockerize-flask-node).
* Link is :
http://149.165.169.89:8080/
* There are 8 pipelines for the 8 microservices: UserManagement, SessionManagement, PostProcessing, APIGateway, ModelExecution, DataRetrieveal, Frontend, Confluentinc-Kafka

## Jmeter testing and result

Please click on the following link to access the Jmeter Testing Details:

https://github.com/airavata-courses/codestorm/wiki/Jmeter-Testing-of-the-Microservices

## Jmeter test results

Login 500 Requests (Summary Report)
![UM-Login-500](https://user-images.githubusercontent.com/46185856/79014688-6a993800-7b39-11ea-8499-c04dba20453c.png)

Login 500 Requests (Graph Results)
![UM-Login-500-1](https://user-images.githubusercontent.com/46185856/79014807-a6cc9880-7b39-11ea-8ebc-2f23980485ea.png)

Login 1000 Requests (Summary Report)
![UM-Login-1000](https://user-images.githubusercontent.com/46185856/79014891-cd8acf00-7b39-11ea-9095-f39e3de16c53.png)

Login 1000 Requests (Graph Results)
![UM-Login-1000-1](https://user-images.githubusercontent.com/46185856/79014927-dda2ae80-7b39-11ea-841c-32d3e57376de.png)

Signup 500 Requests (Summary Report)
![UM-Signup-500](https://user-images.githubusercontent.com/46185856/79015918-c795ed80-7b3b-11ea-924f-e9e9526e5fe2.png)

Signup 500 Requests (Graph Results)
![UM-Signup-500-1](https://user-images.githubusercontent.com/46185856/79015929-cf559200-7b3b-11ea-8466-f3861105ff6e.png)

Signup 1000 Requests (Summary Report)
![UM-Signup-1000](https://user-images.githubusercontent.com/46185856/79015939-d67ca000-7b3b-11ea-981b-6777ea417144.png)

Signup 1000 Requests (Graph Report)
![UM-Signup-1000-1](https://user-images.githubusercontent.com/46185856/79015968-e2686200-7b3b-11ea-9a35-6e434b0ec8ed.png)

Data Retrieval 500 Requests (Summary Report)
![DR-500](https://user-images.githubusercontent.com/46185856/79016336-b7cad900-7b3c-11ea-86e4-a233851a96fa.png)

Data Retrieval 500 Requests (Graph Report)
![DR-500-1](https://user-images.githubusercontent.com/46185856/79016342-bc8f8d00-7b3c-11ea-85a5-97b42555c9fb.png)

Data Retrieval 1000 Requests (Summary Report)
![DR-1000](https://user-images.githubusercontent.com/46185856/79016360-c31e0480-7b3c-11ea-93b3-1c4f65a971ba.png)

Data Retrieval 1000 Requests (Graph Report)
![DR-1000-1](https://user-images.githubusercontent.com/46185856/79016385-cc0ed600-7b3c-11ea-9e8c-4b759a13a115.png)

Model Execution 500 Requests (Summary Report)
![ME-500](https://user-images.githubusercontent.com/46185856/79016972-412edb00-7b3e-11ea-841a-ecb93835dc4c.png)

Model Execution 500 Requests (Graph Report)
![ME-500-1](https://user-images.githubusercontent.com/46185856/79016973-412edb00-7b3e-11ea-9e8b-8e7f9549fd91.png)

Model Execution 1000 Requests (Summary Report)
![ME-1000](https://user-images.githubusercontent.com/46185856/79016974-412edb00-7b3e-11ea-95bc-6dd17ac0efdc.png)

Model Execution 1000 Requests (Graph Report)
![ME-1000-1](https://user-images.githubusercontent.com/46185856/79016970-40964480-7b3e-11ea-8fdc-b56b8b7f2460.png)

Post Processing 500 Requests (Summary Report)
![PP-500](https://user-images.githubusercontent.com/46185856/79017302-f9f51a00-7b3e-11ea-849e-7d831fb1cd6a.png)

Post Processing 500 Requests (Graph Report)
![PP-500-1](https://user-images.githubusercontent.com/46185856/79017304-fa8db080-7b3e-11ea-8dc3-96dc2f36eedd.png)

Post Processing 1000 Requests (Summary Report)
![PP-1000](https://user-images.githubusercontent.com/46185856/79017305-fa8db080-7b3e-11ea-8dcf-1e35a1bee8de.png)

Post Processing 1000 Requests (Graph Report)
![PP-1000-1](https://user-images.githubusercontent.com/46185856/79017301-f9f51a00-7b3e-11ea-81b5-fcde7ead2a64.png)



