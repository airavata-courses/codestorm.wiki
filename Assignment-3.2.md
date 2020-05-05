
## Final Problem Statement:

Implementation of service mesh technologies for the micro services of the codestorm project.

## Differences from Initial Problem Statement:

The codestorm team initially faced a lot of issues while configuration of the different service mesh technologies with current Kubernetes version (1.11.1). In order to overcome the issue, the team had to upgrade the Kubernetes version from (1.11) to (1.14) which is compatible with most other service mesh tools. In order to upgrade the Kubernetes version, the team had to create new VM instances, set up Kubernetes Cluster on the newly created VMs via Ansible scripts and finally deploy the application to the newly generated cluster. This unaccounted change led the team to focus on two service mesh technologies i.e. Istio and LinkerD.

## Problem Statement Development:

The CodeStorm Project comprises of the following micro services:
* User Management
* Session Management
* Data Analysis
* Model Execution
* Post Processing 

Each of these micro services communicate directly with each other. In addition, it was noticed that a upon performing analysis step before data retrieval step led to an application error. Moreover, the application too failed to handle more than 1000 requests. In order to overcome these issues, the team decided to make a use of service mesh technology and the allied tools that could help tide over the above-mentioned issues. The team decided to break the problem statement into following sub-tasks

* Implement a robust communication method between the microservices
* Make the system fault tolerant.
* Ensure that the system is secure
* Make the system scalabale

## Methodology:

* The team realized that all the above-mentioned problems can be solved via usage of the service mesh technologies 
* The team decided to explore and implement the two most popular service mesh technologies i.e. Istio and LinkerD
* These service mesh technologies deploy the side cars OR web proxies for each micro service. In addition, these side cars along with a plethora of configurations can help implement different features like Request Routing, Fault Injection, Traffic Shifting

## Implementation:

### Istio (1.5.2)

* The following steps were followed for the installation process:
  https://slack-redir.net/link?url=https%3A%2F%2Fgithub.com%2FDickChesterwood%2Fistio-fleetman%2Ftree%2Fmaster%2F_course_files%2Fwarmup-exercise

## Evaluation:

## Conclusions and Outcomes:

## Team Member Contributions: