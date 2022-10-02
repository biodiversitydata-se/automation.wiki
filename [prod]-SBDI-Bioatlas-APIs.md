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


