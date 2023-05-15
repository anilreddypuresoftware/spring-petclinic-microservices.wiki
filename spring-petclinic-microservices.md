# 1.Quick Setup
The Spring PetClinic is a sample application designed to show how the Spring stack can be used to build simple, but powerful database-oriented applications. spring-petclinic-microservices can be set up by using three methods one by using the docker-compose method,to start services locally without using docker and  by running the script. To set up the services on AWS instances make some changes to make it work on AWS instances. Changes are mentioned below: -

### 1. First clone the repository
```
# git clone https://github.com/spring-petclinic/spring-petclinic-microservices.git                                                                          
# cd spring-petclinic-microservices/
````
### 2. Change local host to AWS instance IP from these files mentioned below  
```
# vim spring-petclinic-admin-server/src/main/resources/application.yml
# vim spring-petclinic-api-gateway/src/main/resources/application.yml
# vim spring-petclinic-customers-service/src/main/resources/application.yml
# vim spring-petclinic-discovery-server/src/main/resources/application.yml
# vim spring-petclinic-vets-service/src/main/resources/application.yml
# vim spring-petclinic-visits-service/src/main/resources/application.yml
````
### 3. Now deploy the services

- **Starting services locally without Docker**                                                                                                          

  To deploy the services locally without docker we have to start individual microservices from their own sub-directories. Run below mentioned command 
  individually for all microservices and deploy the services.
  ```  
  cd spring-petclinic-config-server
  ../mvnw spring-boot:run
  ````
  **NOTE**:- Please note that supporting services (Config and Discovery Server) must be started before any other application (Customers, Vets, Visits and API).Startup of Tracing server, Admin server, Grafana and Prometheus is optional. 

- **Starting services locally with docker-compose and Java**

  To deploy the services locally with docker-compose and Java first we need to run the script files to compile the package. Run below mentioned command 
  to install the dependencies and deploy the services.
  ``` 
  cd script
  ./run_all.sh 
  ````  

- **Starting services locally with docker-compose**

  To deploy the services using docker-compose first we need to install docker and docker-compose. we have to build images by executing ```./mvnw clean 
  install -P buildDocker``` from a project root. Once images are ready, you can start them with a single command docker-compose up. Run the below- 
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
 
Now open the services in the local browser using the ec2 instance IP and port on which the services are running**
| Services | URL |
| ------------- |:-------------:|
| Spring petclinic| http://```ec2 instance IP```:8080 |
| Spring Cloud Config Server| http://```ec2 instance IP```:8888 |
| Tracing Server (Zipkin)| http://```ec2 instance IP```:9411 |
| Admin Server (Spring boot Admin)| http://```ec2 instance IP```:9090 |
|  Grafana Dashboards| http://```ec2 instance IP```:3000 |
| Prometheus| http://```ec2 instance IP```:9091
| Eureka Server| http://```ec2 instance IP```:8761 |

# 2. Features
