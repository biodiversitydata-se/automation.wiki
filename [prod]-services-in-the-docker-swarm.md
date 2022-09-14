# A single docker-compose-yml-file has all the services
- bas-main
- located here, all services, /home/ubuntu/repos/ala-docker/docker-compose.yml


# docker service list
[2022-09-13] 

## number of containers = 40
```
ubuntu@bas-main:~$ docker service list | wc
     40     201    4805
``` 

## All the services
``` 
ubuntu@bas-main:~$ docker service list
ID             NAME                      MODE         REPLICAS   IMAGE                                                 PORTS
lvmjfrtm7o65   beta_apiservice           replicated   1/1        bioatlas/ala-api:v1.0                                 
qjgr5g5gqeip   beta_biehub               replicated   1/1        bioatlas/ala-biehub:v1.0                              
vclcqqhu9i4g   beta_bieindex             replicated   1/1        bioatlas/ala-bieindex:v1.0                            
0ngm8mila5cg   beta_biocachebackend      replicated   0/1        bioatlas/ala-biocachebackend:v2.6.0                   
zy6jithgnhnk   beta_biocachehub          replicated   1/1        bioatlas/ala-biocachehub:v3.2.9-BAS                   
mg14fcgxghxd   beta_biocacheservice      replicated   1/1        bioatlas/ala-biocacheservice:v2.5.1                   
yavr9ohfs39e   beta_cassandra-1          replicated   1/1        bioatlas/ala-cassandra:v0.5                           
xc67p4psp0wm   beta_cassandra-2          replicated   1/1        bioatlas/ala-cassandra:v0.5                           
9wqrn065c8a4   beta_cassandra-3          replicated   1/1        bioatlas/ala-cassandra:v0.5                           
rldubmcj9fk3   beta_cassandra-4          replicated   1/1        bioatlas/ala-cassandra:v0.5                           
ovqct1qt4mxi   beta_collectory           replicated   1/1        bioatlas/ala-collectory:v1.0                          
xusrnn0jzx1i   beta_dashboard            replicated   1/1        bioatlas/ala-dashboard:v1.0                           
gesal1t265a9   beta_elasticsearch        replicated   1/1        docker.elastic.co/elasticsearch/elasticsearch:7.0.0   
q0gu23m6jk2v   beta_geoserver            replicated   1/1        bioatlas/ala-geoserver:v0.4                           
vpwwfg4nmkt1   beta_imageservice         replicated   1/1        bioatlas/ala-imageservice:v1.0                        
8br58qhekk8l   beta_imagestore           replicated   1/1        bioatlas/ala-imagestore:v1.0                          
z3ishim7r7he   beta_loggerservice        replicated   1/1        bioatlas/ala-loggerservice:v1.0                       
sovymaq7o6uu   beta_mysqldb              replicated   1/1        mysql:5.7                                             
l2esa940gnbv   beta_mysqldbapi           replicated   1/1        mysql:5.7                                             
awwojruatucu   beta_mysqldblogger        replicated   1/1        mysql:5.7                                             
ynbblsad1jgn   beta_mysqldbspecieslist   replicated   1/1        mysql:5.7                                             
urdfimmygrr2   beta_nameindex            replicated   0/1        bioatlas/ala-nameindex:v3.5                           
0aiujkk8eeox   beta_postfix              replicated   1/1        juanluisbaptiste/postfix:latest                       
8pswevqw7cky   beta_postgis              replicated   1/1        mdillon/postgis:9.6-alpine                            
6a41s3bs2ykb   beta_proxy                replicated   1/1        jwilder/nginx-proxy:latest                            
y2ierx55g6mz   beta_psqldbimage          replicated   1/1        postgres:9.6.8-alpine                                 
criihy2jmszy   beta_regions              replicated   1/1        bioatlas/ala-regions:v3.3.5                           
c6rqncvbmofu   beta_sds                  replicated   1/1        bioatlas/ala-sds:v1.1                                 
ql9c4jy0fpme   beta_solr                 replicated   1/1        bioatlas/ala-solr:v0.6                                
xfe4rcdynijc   beta_solr1                replicated   1/1        bioatlas/ala-solrcloud:v0.1                           
oi45lj5g9p1t   beta_solr2                replicated   1/1        bioatlas/ala-solrcloud:v0.1                           
0ezqo9t4diq5   beta_solr3                replicated   1/1        bioatlas/ala-solrcloud:v0.1                           
z745ywqiepyj   beta_solr4                replicated   1/1        bioatlas/ala-solrcloud:v0.1                           
bs6xx6hd5vov   beta_spatialhub           replicated   1/1        bioatlas/ala-spatialhub:v0.4.0.1-bas                  
rodynfe2of5w   beta_spatialservice       replicated   1/1        bioatlas/ala-spatialservice:v0.4                      
j4xtdhkpme90   beta_specieslists         replicated   1/1        bioatlas/ala-specieslists:v3.5.9                      
x2d1vjg13zqo   beta_zookeeper1           replicated   1/1        zookeeper:3.4.14                                      
2pfm92jyvnp3   beta_zookeeper2           replicated   1/1        zookeeper:3.4.14                                      
ynq9tpfs5938   mirroreum_mirroreum       replicated   1/1        ghcr.io/biodiversitydata-se/mirroreum:1.0.2           
```

### Which service is running on which machine ?

#### check 'beta_collectory'
for instance, on which machine is the 'beta_collectory' running ?
- `docker service ps beta_collectory` -> right now on 'cassandra-3'

```
ID             NAME                    IMAGE                          NODE          DESIRED STATE   CURRENT STATE           ERROR     PORTS
vgf5rb0mwb1f   beta_collectory.1       bioatlas/ala-collectory:v1.0   cassandra-3   Running         Running 2 months ago              
14pfadyfbzba    \_ beta_collectory.1   bioatlas/ala-collectory:v1.0   cassandra-4   Shutdown        Shutdown 2 months ago             
1q91yt1v9doj    \_ beta_collectory.1   bioatlas/ala-collectory:v1.0   cassandra-2   Shutdown        Shutdown 2 months ago             
9wyd9wk2ezww    \_ beta_collectory.1   bioatlas/ala-collectory:v1.0   cassandra-3   Shutdown        Shutdown 3 months ago             
130mj05w95c4    \_ beta_collectory.1   bioatlas/ala-collectory:v1.0   cassandra-2   Shutdown        Shutdown 3 months ago    
```

#### check 'beta_mysqldb'
- `docker service ps beta_mysqldb`

```
ID             NAME                 IMAGE       NODE          DESIRED STATE   CURRENT STATE           ERROR     PORTS
5oeymsulc6wj   beta_mysqldb.1       mysql:5.7   solr-2        Running         Running 3 months ago              
18n6kf12q20q    \_ beta_mysqldb.1   mysql:5.7   cassandra-2   Shutdown        Shutdown 3 months ago             
li3o5hlbr18j    \_ beta_mysqldb.1   mysql:5.7   cassandra-2   Shutdown        Shutdown 3 months ago  
```