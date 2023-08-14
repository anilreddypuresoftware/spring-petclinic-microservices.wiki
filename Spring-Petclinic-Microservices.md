##  1. Quick Setup
The Spring PetClinic is a sample application designed to show how the Spring stack can be used to build simple, but powerful database-oriented applications. Spring-petclinic-microservices can be set up by using three methods one by using the docker-compose method, to start services locally without using docker and  by running the script. To set up the services on AWS instances make changes as mentioned below:

**1.** **First clone the repository**
```
# git clone https://github.com/spring-petclinic/spring-petclinic-microservices.git                                                                          
# cd spring-petclinic-microservices/
````

**2.** **Now deploy the services**

- **Starting services locally without Docker**                                                                                                          

  To deploy the services locally without docker we have to start individual microservices from their own sub-directories. Run below mentioned command 
  individually for all microservices to deploy the services.
  ```  
  cd spring-petclinic-config-server
  ../mvnw spring-boot:run
  ````
  **NOTE**:- Please note that supporting services (Config and Discovery Server) must be started before any other application (Customers, Vets, Visits and API). Starting Tracing server, Admin server, Grafana and Prometheus is optional. 

- **Starting services locally with docker-compose and Java**

  To deploy the services locally with docker-compose and Java first we need to run the script files to compile the package. Run the command mentioned below to install the dependencies and deploy the services.
  ``` 
  cd script
  ./run_all.sh 
  ````  

- **Starting services locally with docker-compose**

  To deploy the services using docker-compose first we need to install docker and docker-compose. We have to build images by executing ```./mvnw clean 
  install -P buildDocker``` from project root. Once images are ready, you can start them with a single command ```docker-compose up```. Run the below- 
  mentioned command to install docker and deploy the services.
    ```
    apt install docker.io docker-compose -y 
    ./mvnw clean install -P buildDocker
    docker-compose up
    ````
  - Now check all the images are build by using below mentioned command:-
    ```
    # ./mvnw clean install -P buildDocker
    # docker images
    REPOSITORY                                           TAG       IMAGE ID       CREATED              SIZE
    springcommunity/spring-petclinic-api-gateway         latest    2eeb463c3e03   52 seconds ago       520MB
    springcommunity/spring-petclinic-discovery-server    latest    f16710de8a29   About a minute ago   511MB
    springcommunity/spring-petclinic-config-server       latest    d3e702e8beb7   About a minute ago   498MB
    springcommunity/spring-petclinic-visits-service      latest    a214ccadfd3b   2 minutes ago        536MB
    springcommunity/spring-petclinic-vets-service        latest    ba531657059a   2 minutes ago        537MB
    springcommunity/spring-petclinic-customers-service   latest    62aa2ab39eeb   2 minutes ago        536MB
    springcommunity/spring-petclinic-admin-server        latest    5ae373ae50b1   3 minutes ago        507MB
    prom/prometheus                                      latest    cd1927291d25   4 minutes ago        228MB
    eclipse-temurin                                      17        c83e061ebfc9   4 minutes ago        451MB
    openzipkin/zipkin                                    latest    9b76409f327b   6 minutes ago        181MB
    grafana/grafana                                      latest    a88e589a0fbb   10 minitues ago      297MB
    ```
  - Now check all the container are running by using below mentioned command:-
    ```
    # docker-compose ps
    Name                     Command                  State                             Ports
    --------------------------------------------------------------------------------------------------------------------
    admin-server        ./dockerize -wait=tcp://di ...   Up             0.0.0.0:9090->9090/tcp,:::9090->9090/tcp
    api-gateway         ./dockerize -wait=tcp://di ...   Up             0.0.0.0:8080->8080/tcp,:::8080->8080/tcp, 8081/tcp
    config-server       java org.springframework.b ...   Up             0.0.0.0:8888->8888/tcp,:::8888->8888/tcp
    customers-service   ./dockerize -wait=tcp://di ...   Up             0.0.0.0:8081->8081/tcp,:::8081->8081/tcp
    discovery-server    ./dockerize -wait=tcp://co ...   Up             0.0.0.0:8761->8761/tcp,:::8761->8761/tcp
    grafana-server      /run.sh                          Up             0.0.0.0:3000->3000/tcp,:::3000->3000/tcp
    prometheus-server   /bin/prometheus --config.f ...   Up             0.0.0.0:9091->9090/tcp,:::9091->9090/tcp
    tracing-server      start-zipkin                     Up (healthy)   9410/tcp, 0.0.0.0:9411->9411/tcp,:::9411->9411/tcp
    vets-service        ./dockerize -wait=tcp://di ...   Up             8081/tcp, 0.0.0.0:8083->8083/tcp,:::8083->8083/tcp
    visits-service      ./dockerize -wait=tcp://di ...   Up             0.0.0.0:8082->8082/tcp,:::8082->8082/tcp, 9090/tcp
    ```
  - Now check the UI on your local browser with ```https://<Any worker node IP>:<port number of any service>```. 
 
**Now open the services in the local browser using the ec2 instance IP and port on which the services are running**
| Services | URL |
| ------------- |:-------------:|
| Spring petclinic| http://```ec2 instance IP```:8080 |
| Spring Cloud Config Server| http://```ec2 instance IP```:8888 |
| Tracing Server (Zipkin)| http://```ec2 instance IP```:9411 |
| Admin Server (Spring boot Admin)| http://```ec2 instance IP```:9090 |
|  Grafana Dashboards| http://```ec2 instance IP```:3000 |
| Prometheus| http://```ec2 instance IP```:9091
| Eureka Server| http://```ec2 instance IP```:8761 |

##  2. Features

### 2.1.  Spring petclinic

Spring PetClinic is a sample application designed to show how the Spring stack can be used to build simple, but powerful database-oriented applications. This service runs on port ```8080``` and can be accessed using this ```http://<ec2-instance-IP>:8080``` URL on your local browser.

<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/4f1ccea0-f879-4431-b5f8-7b22f22e9bee.png width=75%>

To register in this spring petclinic we need to fill the details as mentioned below:

<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/d95e2cac-a6d2-47a6-8301-4082538af297.png width=75%>

After adding the owner information, we need to add the pet's information and fill the details of pet's as pet's name, pet's birth date, type of pet etc.

<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/3130bc80-0e3d-471e-bb1c-7de6dfdad604.png width=75%>
<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/0d13fa88-7be0-4a45-9d36-05d5ac20b55d.png width=75%>

### 2.2.  Spring Cloud Config Server

Spring Cloud Config is Spring's client/server approach for storing and serving distributed configurations across multiple applications and environments.
This configuration store is ideally versioned under Git version control and can be modified at application runtime. By this server we are able to access the reference manual Spring Cloud Config. This service runs on port ```8888``` and can be accessed using this ```http://<ec2-instance-IP>:8888``` URL on your local browser.

<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/f614841e-4696-4502-bfa9-9c4a14290ed2.png width=75%>

### 2.3.  Tracing Server (Zipkin)

Zipkin is a Java-based distributed tracing system to collect and look up data from distributed systems. Too many things could happen when a request to an HTTP application is made. A request could include a call to a database engine, to a cache server, or any other dependency like another microservice. This service runs on port ```9411``` and can be accessed using this ```http://<ec2-instance-IP>:9411``` URL on your local browser.

<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/7c301b73-93e1-46f1-8491-ffd69d167b67.png width=75%>

### 2.4. Eureka Server 

Eureka Server is an application that holds the information about all client-service applications. Eureka Server is also known as Discovery Server. This service runs on port ```8761``` and can be accessed using this ```http://<ec2-instance-IP>:8761``` URL on your local browser.

<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/06873555-426c-4ea5-9491-c380aeb29831.png width=75%>

Every Micro service will register into the Eureka server and Eureka server knows all the client applications running on each port and IP address.

<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/e4eaa17d-ddec-4e8d-bb32-ff3e98616f36.png width=75%>
<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/b13e9e76-d388-4378-835b-f329d598ee8a.png width=75%>

### 2.5.  Grafana Dashboards

Grafana is a multi-platform open source analytics and interactive visualization web application. It provides charts, graphs, and alerts for the web when connected to supported data sources. It can be easily installed using Docker or Docker Compose. This service runs on port ```3000``` and can be accessed using this ```http://<ec2-instance-IP>:3000``` URL on your local browser.

<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/0738004c-0361-4b05-aadd-8af3b94f0370.png width=75%>

Grafana dashboard supports multiple panels in a single grid. We can visualize results from multiple data sources simultaneously.

<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/fdc1ac1b-d3de-4f73-b10e-79726536dcf9.png width=75%>

Grafana allows us to query, visualize, alert on, and understand your metrics no matter where they are stored. Create, explore, and share beautiful dashboards with your team and foster a data-driven culture.

<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/0cac1917-0a48-4a95-95bc-98eba5cb58f3.png width=75%>
<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/1585c9a9-68cf-4621-946e-ac992242de74.png width=75%>

### 2.6. Prometheus 

Prometheus is an open-source systems monitoring and alerting toolkit. It collects and stores its metrics as time series data, i.e. metrics information is stored with the timestamp at which it was recorded, alongside optional key-value pairs called labels. This service runs on port ```9091``` and can be accessed using this ```http://<ec2-instance-IP>:9091``` URL on your local browser.

<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/6d679b35-8ebf-48e6-b9ad-001814ba2807.png width=75%>
<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/e94b0753-c794-4e7c-9c8d-7cfc20f5c792.png width=75%>

The below mentioned are the Runtime, Build Information of working directory and targets of endpoints.

<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/433c69b6-0ebc-4ca3-8464-61f4a018f0d1.png width=75%>
<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/f293638f-8506-4aa5-8128-b0232d63f3d1.png width=75%>
<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/af15ecab-729f-4b76-90ec-0c9577ce1182.png width=75%>

### 2.7.  Spring Boot Admin Server

Spring Boot Admin is a web application, used for managing and monitoring Spring Boot applications. This service runs on port ```8080```. We can access the Spring Boot Admin server dashboard by entering this ```http://<ec2-instance-IP>:9090``` URL on your local browser . In the dashboard, you will see the first registered application, your Spring Boot Admin server.

<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/e92722f3-09af-4a09-b673-2012fb485a66.png width=75%>

Spring Boot Admin Server is an application used to manage and monitor microservice application. Admin server is the central point from where you can configure, Monitor and manage all resources of a domain.

<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/0bf2dae5-7e03-496c-b948-36d2289f5bef.png width=75%>
<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/c05420c6-9cd3-4335-a0b6-a73f46570517.png width=75%>
<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/05478801-01a7-4926-8496-d21a37472133.png width=75%>
 
### 2.8.  API-Gateway Server

API Gateway acts as a "front door" for applications to access data, business logic, or functionality from your backend services, such as workloads running on Amazon Elastic Compute Cloud (Amazon EC2). By default spring boot application starts on port number ```9090```.

<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/c5dc8deb-396f-41fe-ad28-9b9757cdfc69.png width=75%>
<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/af44740b-fbab-436b-9dea-7c738ccb6549.png width=75%>
<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/df66b737-1952-480e-949d-49c2058539dc.png width=75%>

### 2.9.  Customers-Service

Spring boot service component is defined as a class file that includes the Service annotation and allows developers to add business functionalities. By default spring boot application starts on port number ```9090```.

<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/06ef84cd-0737-4001-a096-168b0e56ca6d.png width=75%>
<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/1ee99cfe-cacf-497e-9a77-2f422b55f83e.png width=75%>
<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/e350b67e-ae8c-4d06-8b06-babea380d1a3.png width=75%>

### 2.10. Vets-Service

Vets service provide care for animals in veterinary hospitals. Carry out regular health checks and give vaccinations. By default spring boot application starts on port number ```9090```. 

<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/90acf0fc-0615-4b9b-a694-2a75240861a1.png width=75%>
<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/ce479a74-a6b4-4491-b120-245eb0a2fa8d.png width=75%>
<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/96c09b9b-6e55-4936-a489-e492295b316a.png width=75%>

### 2.11.  Visits-Service

Visit services may include, but are not limited to, lodging, camp- grounds, food service, tours, recreational activities, guiding, transportation, and equipment rental. By default spring boot application starts on port number ```9090```.

<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/b80940cb-4c01-486c-87e5-9bc2a27d7c44.png width=75%>
<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/f2e6b8ab-748d-455f-835d-17946a6dbbe0.png width=75%>
<img src=https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/e2a649ee-f362-4f31-8e84-b86041ae2e57.png width=75%>


## 3. Performance Testing using Locust.io

To run the locust first we need to install some dependencies to run the script. Please run the below mentioned commands to install the dependencies.

```
# sudo apt install python3-locust
# pip3 install locust
# pip3 install faker
```
### 3.1. Creating Multiple fake users using locust

First, we need to create a python file that will store the host IP and the number of users which we want to create. Please use the below mentioned command to create a file. Make sure to put the ec2 instance IP in the host.

```
# cat <<EOF> environmentVariable.py
host = "<EC2 Instance IP>"
user = 20
EOF
```
Now create a python script that will create users. Please use the below mentioned script to create a python file with the name ```locustfile.py```.

```
from locust import HttpUser, task, constant, TaskSet, between

from faker import Faker

from random import randint,choice
import json
import os.path
import time
import response

fake = Faker()

seconds = time.time()


class UserBehavior(TaskSet):

    @task
    def home_page(self):
        with self.client.get("/#!/welcome",catch_response=True) as response:
            if response.status_code == 200:
                response.success()
                print(f"home page")

    @task
    def vets_page(self):
        with self.client.get("/api/vet/vets",catch_response=True)  as response:
            if response.status_code == 200:
                response.success()
                print(f"vets page")

    @task
    def pets_page(self):
        with self.client.get("/api/customer/petTypes",catch_response=True) as response:
            if response.status_code == 200:
                response.success()
                print(f"pets page")

    @task
    def owner_page(self):
        with self.client.get("/api/customer/owners",catch_response=True) as response:
           if response.status_code == 200:
                response.success()
                print(f"owners page successfull")

                @task
                def add_pet(self):
                      random_owner=choice(response.json())
                      owner_ID=random_owner["id"]
                      headers= {"Content-Type": "application/json"}
                      pet=str(randint(1,6))
                      data_pet={"id":0,"name":fake.first_name(),"birthDate":"2023-05-23T18:30:00.000Z","typeId":pet}
                      with self.client.post("/api/customer/owners/"+str(owner_ID)+"/pets", json=data_pet,headers=headers,catch_response=True) as response1:
                          print(f"Pet registed successfully")
                add_pet(self)

    @task
    def user_creation(self):
       headers= {"Content-Type": "application/json"}
       data={"firstName": fake.first_name(),
            "lastName":  fake.last_name(),
            "address": fake.address(),
            "city": fake.city(),
            "telephone": 909029209023
                    }
       with self.client.post("/api/customer/owners", json=data,headers=headers,catch_response=True) as response:
             print(f"user created")

class WebsiteUser(HttpUser):
        tasks = [UserBehavior]
        wait_time = constant(1)
        host = "http://<ec2 instance ip>:<port no>"
```

To run the script use below mentioned command to run the script.

```# locust -f signUP.py```

The service will open at port ```8089```. To view the locust open this ```http://<EC2-Instance IP>:8089``` URL in your local browser.

<img src =https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/3fe51b2e-a288-4fac-a569-419d5234b15b.png width=75%>

For this test, we have set the number of users as 100 and the swan rate to 20 you can also increase or decrease the value to change the load. After setting up the vales click on “Start swarming”. This will start the locust script.

<img src =https://github.com/anilreddypuresoftware/spring-petclinic-microservices/assets/92432529/e4d8c165-fde3-44c4-a033-ebb404abd1cf.png width=75%>

This UI is showing the results of load/performance testing of the Lakeside.

To stop the test click on stop or ```ctrl+c``` in the terminal in with locust service running.
