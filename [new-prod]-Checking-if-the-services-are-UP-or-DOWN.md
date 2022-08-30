# run on the manager-node

## List 1: docker stack ls 
Overview of the services 

`docker stack ls`
```
NAME              SERVICES   ORCHESTRATOR
apiservice        2          Swarm
authentication    7          Swarm
biocache          3          Swarm
biocachebackend   1          Swarm
cassandra         4          Swarm
collectory        2          Swarm
dashboard         1          Swarm
emailserver       1          Swarm
httpproxy         1          Swarm
imageservice      4          Swarm
loggerservice     2          Swarm
nameindex         1          Swarm
portainer         2          Swarm
regions           1          Swarm
sds               1          Swarm
solrcloud         7          Swarm
spatial           4          Swarm
species           3          Swarm
specieslists      2          Swarm
wordpress         6          Swarm

```

## Stop and Start Services
- find the service with `docker stack ls` 
- use the following script
- **STOP:** /opt/sbdi/bin/stop_docker_app 'service'
- **START:** /opt/sbdi/bin/start_docker_app 'service'

example: Stop and Start the 'spatial'-service
- **STOP:** /opt/sbdi/bin/stop_docker_app spatial
- **START:** /opt/sbdi/bin/start_docker_app spatial
 
## List 2: docker service ls
Check what services are on.

Should be 56
``` 
docker service ls | wc
     56     292    7471
```

All the services - `docker service ls`

```
ID             NAME                                MODE         REPLICAS   IMAGE                                                 PORTS
ix9gpzokka1g   apiservice_apiservice               replicated   1/1        bioatlas/ala-api:v1.0                                 
wj9v0daoqzaz   apiservice_mysqldbapi               replicated   1/1        mysql:5.7                                             
wkake2707v7h   authentication_apikey               replicated   1/1        bioatlas/ala-apikey:v1.5                              
goj0djrqzwfb   authentication_casmanage            replicated   1/1        bioatlas/ala-cas-management:v5.3                      
kfdxor9ii8lj   authentication_casserver            replicated   1/1        bioatlas/ala-cas:v5.3.12-2                            
pc4ouhnd1qx7   authentication_mongodbcas           replicated   1/1        mongo:3.4.6                                           
a34e10xz1id7   authentication_mysqldbapikey        replicated   1/1        mysql:5.7                                             
iko7cuwiflyz   authentication_mysqldbcas           replicated   1/1        mysql:5.7                                             
k1wxobvuy3z1   authentication_userdetails          replicated   1/1        bioatlas/ala-userdetails:v2.4-sbdi                    
ev4il5dgouxx   biocache_biocachehub                replicated   1/1        bioatlas/ala-biocachehub:v3.2.9-BAS                   
sev633stmvwb   biocache_biocacheservice            replicated   1/1        bioatlas/ala-biocacheservice:v2.5.1                   
t74a1wejmwup   biocache_postfix                    replicated   1/1        juanluisbaptiste/postfix:latest                       
0skwzaa5vrln   biocachebackend_biocachebackend     replicated   0/1        bioatlas/ala-biocachebackend:v2.6.1                   
cvebrfhaz1zc   cassandra_cassandra-1               replicated   1/1        bioatlas/ala-cassandra:v0.5                           
jg6it0l0lgvm   cassandra_cassandra-2               replicated   1/1        bioatlas/ala-cassandra:v0.5                           
n6cnt3cxhdw3   cassandra_cassandra-3               replicated   1/1        bioatlas/ala-cassandra:v0.5                           
fjqgg5sw99kr   cassandra_cassandra-4               replicated   1/1        bioatlas/ala-cassandra:v0.5                           
um0etlv8ccy1   collectory_collectory               replicated   1/1        bioatlas/ala-collectory:v1.0                          
q4aykhsy3mbn   collectory_mysqldb                  replicated   1/1        mysql:5.7                                             
slq53qmg3buh   dashboard_dashboard                 replicated   1/1        bioatlas/ala-dashboard:v1.0                           
rlpvlf45wi7z   emailserver_mailserver              replicated   1/1        mailserver/docker-mailserver:10.5.0                   *:25->25/tcp, *:143->143/tcp, *:465->465/tcp, *:587->587/tcp, *:993->993/tcp, *:2525->2525/tcp, *:10143->10143/tcp, *:10465->10465/tcp, *:10587->10587/tcp, *:10993->10993/tcp
sl3vt5s9ejik   httpproxy_nginx-proxy               replicated   1/1        nginx:1-alpine                                        *:80->80/tcp
l1e26000jkyf   imageservice_elasticsearch          replicated   1/1        docker.elastic.co/elasticsearch/elasticsearch:7.0.0   
gj4ivpwmyzyy   imageservice_imageservice           replicated   1/1        bioatlas/ala-imageservice:v1.0                        
6hdm0ouc5k5f   imageservice_imagestore             replicated   1/1        bioatlas/ala-imagestore:v1.0                          
kkzhzflxuzme   imageservice_psqldbimage            replicated   1/1        postgres:9.6.8-alpine                                 
ulx6rtm13kd5   loggerservice_loggerservice         replicated   1/1        bioatlas/ala-loggerservice:v1.0                       
jlsxwz40fscd   loggerservice_mysqldblogger         replicated   1/1        mysql:5.7                                             
j26t96adx5ut   nameindex_nameindex                 replicated   0/1        bioatlas/ala-nameindex:v3.5-squash                    
sxdys9koj3k4   portainer_agent                     global       11/11      portainer/agent:latest                                
3rcdhcaqc857   portainer_portainer                 replicated   1/1        portainer/portainer:latest                            
4ylykzz3s0uo   regions_regions                     replicated   1/1        bioatlas/ala-regions:v3.3.5                           
opba3ld2tj25   sds_sds                             replicated   1/1        bioatlas/ala-sds:v1.1                                 
1zm6021jattk   solrcloud_solr1                     replicated   1/1        bioatlas/ala-solrcloud:v0.1                           
lnzpq0vir5b3   solrcloud_solr2                     replicated   1/1        bioatlas/ala-solrcloud:v0.1                           
k59066s174xo   solrcloud_solr3                     replicated   1/1        bioatlas/ala-solrcloud:v0.1                           
sv73n8pwq4u1   solrcloud_solr4                     replicated   1/1        bioatlas/ala-solrcloud:v0.1                           
z79y2rf01kli   solrcloud_zookeeper1                replicated   1/1        zookeeper:3.4.14                                      
xxamcoo4i0je   solrcloud_zookeeper2                replicated   1/1        zookeeper:3.4.14                                      
hv526483w1qw   solrcloud_zookeeper3                replicated   1/1        zookeeper:3.4.14                                      
p4iak2afc76e   spatial_geoserver                   replicated   1/1        bioatlas/ala-geoserver:v0.4                           
to6qtp117cr2   spatial_postgis                     replicated   1/1        mdillon/postgis:9.6-alpine                            
blqjhwykfr87   spatial_spatialhub                  replicated   1/1        bioatlas/ala-spatialhub:v0.4.0.1-bas                  
2l9o0ga4ubas   spatial_spatialservice              replicated   1/1        bioatlas/ala-spatialservice:v0.4                      
kt8qpndwva91   species_biehub                      replicated   1/1        bioatlas/ala-biehub:v1.0                              
0gruvoxwnv0v   species_bieindex                    replicated   1/1        bioatlas/ala-bieindex:v1.0                            
8idet9z8pfyk   species_solr                        replicated   1/1        bioatlas/ala-solr:v0.6                                
ohtwb0ccpy1z   specieslists_mysqldbspecieslist     replicated   1/1        mysql:5.7                                             
ymih8vv6w21g   specieslists_specieslists           replicated   1/1        bioatlas/ala-specieslists:v3.5.9                      
cfoxyqv7fdr5   wordpress_mysqldb-wordpress-docs    replicated   1/1        mysql:5.7                                             
3v8aq39ap70b   wordpress_mysqldb-wordpress-main    replicated   1/1        mysql:5.7                                             
2sj49ascq7s6   wordpress_mysqldb-wordpress-tools   replicated   1/1        mysql:5.7                                             
jwj4bw95vkb6   wordpress_wordpress-docs            replicated   1/1        wordpress:latest                                      
qb15ucc89azh   wordpress_wordpress-main            replicated   1/1        wordpress:latest                                      
m4c6l9swjbnz   wordpress_wordpress-tools           replicated   1/1        wordpress:latest
```

## Check the logs: docker service logs -f  'service' 
- First: Look for  the service-name from `docker service ls` (column 'NAME')
- docker service logs -f  'service'

Example: checking the logs for the spatial_spatialservice 
``` 
docker service logs -f  spatial_spatialservice
```

# which machine is a service on ?
- docker service ps 'service'


docker service ps spatial_spatialservice -> 'NODE' -> uat-solr-4

```
ID             NAME                       IMAGE                              NODE         DESIRED STATE   CURRENT STATE         ERROR     PORTS
oi54002t9uw1   spatial_spatialservice.1   bioatlas/ala-spatialservice:v0.4   uat-solr-4   Running         Running 9 hours ago

```


# log into a container from the manager
- /opt/sbdi/bin/service_exec -it 'service' bash
- /opt/sbdi/bin/service_exec -it spatial_spatialservice bash