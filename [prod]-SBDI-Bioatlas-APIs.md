# The service is running in a 'docker swarm'

# Our API:s , Documentation about
- https://biodiversitydata.se/explore-analyze/use-your-own-tools/our-apis/ 

## configuration-file
- /home/ubuntu/repos/ala-docker/config/webapi-config.properties
- the configuration-file is used in the compose-file

## api.biodiversitydata.se
- https://api.biodiversitydata.se/ 

## snippet from swarm-docker-compose.yml

``` 
  apiservice:
    image: bioatlas/ala-api:v1.0
    depends_on:
      - mysqldbapi
    environment:
      JAVA_OPTS: -Xmx4g -Xms128m -Xss256k -Djava.awt.headless=true -Djava.security.egd=file:/dev/./urandom -Dlog4j2.formatMsgNoLookups=true
    env_file: ./env/.envapi
    configs:
      - source: config_apiservice
        target: /tmp/webapi-config.properties
    command: /bin/ash -c "envsubst < /tmp/webapi-config.properties > /data/webapi/config/webapi-config.properties && catalina.sh run"
    networks:
      - basnet

  mysqldbapi:
    image: mysql:5.7
    env_file: ./env/.envapi
    volumes:
      - db_data_apiservice:/var/lib/mysql
    networks:
      - basne 
```


## Check the health of the api-service

```
ubuntu@bas-main:~/repos/ala-docker$ docker service ls | grep api
lvmjfrtm7o65   beta_apiservice           replicated   1/1        bioatlas/ala-api:v1.0                                 
l2esa940gnbv   beta_mysqldbapi           replicated   1/1        mysql:5.7
```

### troubleshoot
- `docker service ps beta_apiservice`
- `docker service ps beta_mysqldbapi`

**the beta_apiservice*** 
``` 
ubuntu@bas-main:~/repos/ala-docker$ docker service ps beta_apiservice 
ID             NAME                    IMAGE                   NODE          DESIRED STATE   CURRENT STATE         ERROR                         PORTS
l1vjyxw3xa7o   beta_apiservice.1       bioatlas/ala-api:v1.0   cassandra-4   Running         Running 13 days ago                                 
6qnbqz5ja6ae    \_ beta_apiservice.1   bioatlas/ala-api:v1.0   cassandra-1   Shutdown        Failed 13 days ago    "task: non-zero exit (255) 
```

**the beta_mysqldbapi**
```  
ubuntu@bas-main:~/repos/ala-docker$ docker service ps beta_mysqldbapi 
ID             NAME                    IMAGE       NODE          DESIRED STATE   CURRENT STATE           ERROR                         PORTS
5eg4z0vzioqr   beta_mysqldbapi.1       mysql:5.7   cassandra-4   Running         Running 13 days ago                                   
4q9jnxl2nnec    \_ beta_mysqldbapi.1   mysql:5.7   cassandra-3   Shutdown        Failed 13 days ago      "task: non-zero exit (255)"   
7yb8itxh7gt8    \_ beta_mysqldbapi.1   mysql:5.7   cassandra-3   Shutdown        Shutdown 3 months ago   
```

# logs
- for the apiservice -> docker service logs -f beta_apiservice 
- for the api-db -> docker service logs -f beta_mysqldbapi 


## Error log
```   
eta_apiservice.1.6qnbqz5ja6ae@cassandra-1    | 16-Sep-2022 12:02:36.493 INFO [http-nio-8080-exec-107] org.apache.coyote.http11.Http11Processor.service Error parsing HTTP request header
beta_apiservice.1.6qnbqz5ja6ae@cassandra-1    |  Note: further occurrences of HTTP header parsing errors will be logged at DEBUG level.
beta_apiservice.1.6qnbqz5ja6ae@cassandra-1    |  java.lang.IllegalArgumentException: Invalid character found in the request target. The valid characters are defined in RFC 7230 and RFC 3986
beta_apiservice.1.6qnbqz5ja6ae@cassandra-1    | 	at org.apache.coyote.http11.Http11InputBuffer.parseRequestLine(Http11InputBuffer.java:490)
beta_apiservice.1.6qnbqz5ja6ae@cassandra-1    | 	at org.apache.coyote.http11.Http11Processor.service(Http11Processor.java:684)
beta_apiservice.1.6qnbqz5ja6ae@cassandra-1    | 	at org.apache.coyote.AbstractProcessorLight.process(AbstractProcessorLight.java:66)
beta_apiservice.1.6qnbqz5ja6ae@cassandra-1    | 	at org.apache.coyote.AbstractProtocol$ConnectionHandler.process(AbstractProtocol.java:808)
beta_apiservice.1.6qnbqz5ja6ae@cassandra-1    | 	at org.apache.tomcat.util.net.NioEndpoint$SocketProcessor.doRun(NioEndpoint.java:1498)
beta_apiservice.1.6qnbqz5ja6ae@cassandra-1    | 	at org.apache.tomcat.util.net.SocketProcessorBase.run(SocketProcessorBase.java:49)
beta_apiservice.1.6qnbqz5ja6ae@cassandra-1    | 	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1149)
beta_apiservice.1.6qnbqz5ja6ae@cassandra-1    | 	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:624)
beta_apiservice.1.6qnbqz5ja6ae@cassandra-1    | 	at org.apache.tomcat.util.threads.TaskThread$WrappingRunnable.run(TaskThread.java:61)
beta_apiservice.1.6qnbqz5ja6ae@cassandra-1    | 	at java.lang.Thread.run(Thread.java:748)
beta_apiservice.1.6qnbqz5ja6ae@cassandra-1    | 
 
``` 