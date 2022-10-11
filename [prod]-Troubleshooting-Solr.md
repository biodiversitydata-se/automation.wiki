# Solr
- https://solr.apache.org/ 

# Action taken to fix the issue
- Reload the Solr containers on beta_solr3 and beta_solr1

```
docker service update --force beta_solr1
docker service update --force beta_solr2
docker service update --force beta_solr3
docker service update --force beta_solr4
```

# Repo for the compose-file
- https://github.com/bioatlas/ala-docker/blob/master/swarm-solr-cloud.yml 

## Solr on 2 nodes 
- 4 Solr-instances running on 2 nodes [Constraints: solr-1, solr-2]
- 2 zookeeper-instances running on 2 nodes [Constraints: solr-1, solr-2]


# History of errors
Previously reported by ma.pr that Solr was down.

- 2022-04-21 
- 2022-04-26
- 2022-06-02 

# Reported from a user
user is -> ma.pr

## Date 2022-08-18
- Inkommet mail från en användare
- "Såg fö. att occurrence search inte fungerar just nu (men ni kanske håller på med något där):" 
- Error is 'No live SolrServers available to handle this request'

```
https://records.biodiversitydata.se/occurrences/search?q=qid%3A1660814970467&lang=en-GB

Samma sak vid alla Occurrence sök tror jag:
https://records.biodiversitydata.se/#tab_simpleSearch osv.
Exv:
https://records.biodiversitydata.se/occurrences/search?taxa=alces+alces
```


### Problem - Solr seems to be down
- [prod], log into bas-main, change to user = ubuntu

We identify Solr containers with: `docker service ls | grep solrcloud`

```
ubuntu@bas-main:~$ docker service ls | grep solrcloud
xfe4rcdynijc   beta_solr1                replicated   1/1        bioatlas/ala-solrcloud:v0.1                           
oi45lj5g9p1t   beta_solr2                replicated   1/1        bioatlas/ala-solrcloud:v0.1                           
0ezqo9t4diq5   beta_solr3                replicated   1/1        bioatlas/ala-solrcloud:v0.1                           
z745ywqiepyj   beta_solr4                replicated   1/1        bioatlas/ala-solrcloud:v0.1
```

#### Indicators

- Not much memory is used on the hosts where the Solr containers are running
- (The opposite could _probably_ also be true.)


##### Log into 'solr-1' and 'solr-2'

```
ubuntu@solr-1:~$ free -h
              total        used        free      shared  buff/cache   available
Mem:           15Gi       1.1Gi        11Gi       2.0Mi       2.9Gi        14Gi
Swap:          23Gi        82Mi        23Gi

Compared to:
ubuntu@solr-2:~$ free -h
              total        used        free      shared  buff/cache   available
Mem:           15Gi        15Gi       165Mi       1.0Mi       390Mi       216Mi
Swap:          23Gi       4.7Gi        19Gi

```

(We expect solr-1 node to have more memory allocated to Solr container)

##### log into bas-main

- A number of restarts detected

Like: Where `xfe4rcdynijc`is the ID of the container running on beta_solr1 
```
ubuntu@bas-main:~$ docker service ps xfe4rcdynijc
ID             NAME               IMAGE                         NODE      DESIRED STATE   CURRENT STATE           ERROR     PORTS
hy1wr1z7yk52   beta_solr1.1       bioatlas/ala-solrcloud:v0.1   solr-1    Running         Running 16 hours ago              
migl33nesfou    \_ beta_solr1.1   bioatlas/ala-solrcloud:v0.1   solr-1    Shutdown        Shutdown 16 hours ago             
dnj6cd1hlysm    \_ beta_solr1.1   bioatlas/ala-solrcloud:v0.1   solr-1    Shutdown        Shutdown 17 hours ago             
p4h21herakvd    \_ beta_solr1.1   bioatlas/ala-solrcloud:v0.1   solr-1    Shutdown        Shutdown 9 days ago               
```


Compared to: Where `oi45lj5g9p1t`is the ID of the container running on beta_solr2

```
ubuntu@bas-main:~$ docker service ps oi45lj5g9p1t
ID             NAME           IMAGE                         NODE      DESIRED STATE   CURRENT STATE         ERROR     PORTS
lybf08w1q8uw   beta_solr2.1   bioatlas/ala-solrcloud:v0.1   solr-2    Running         Running 3 weeks ago             

```

# Action taken to fix the issue
- Reload the Solr containers on beta_solr3 and beta_solr1

ubuntu@bas-main:~$ docker service update --force 0ezqo9t4diq5

ubuntu@bas-main:~$ docker service update --force xfe4rcdynijc


##  Check again
- docker service ps xfe4rcdynijc
- docker service ps 0ezqo9t4diq5

```
ubuntu@bas-main:~$ docker service ps xfe4rcdynijc
ID             NAME               IMAGE                         NODE      DESIRED STATE   CURRENT STATE           ERROR     PORTS
rpjdro0j0gbn   beta_solr1.1       bioatlas/ala-solrcloud:v0.1   solr-1    Running         Running 3 hours ago               
hy1wr1z7yk52    \_ beta_solr1.1   bioatlas/ala-solrcloud:v0.1   solr-1    Shutdown        Shutdown 3 hours ago              
migl33nesfou    \_ beta_solr1.1   bioatlas/ala-solrcloud:v0.1   solr-1    Shutdown        Shutdown 20 hours ago             
dnj6cd1hlysm    \_ beta_solr1.1   bioatlas/ala-solrcloud:v0.1   solr-1    Shutdown        Shutdown 20 hours ago             
p4h21herakvd    \_ beta_solr1.1   bioatlas/ala-solrcloud:v0.1   solr-1    Shutdown        Shutdown 9 days ago   
```

AND

```
ubuntu@bas-main:~$ docker service ps 0ezqo9t4diq5
ID             NAME               IMAGE                         NODE      DESIRED STATE   CURRENT STATE           ERROR     PORTS
8as7ycjmhcpn   beta_solr3.1       bioatlas/ala-solrcloud:v0.1   solr-1    Running         Running 3 hours ago               
ctm1aa43iszv    \_ beta_solr3.1   bioatlas/ala-solrcloud:v0.1   solr-1    Shutdown        Shutdown 3 hours ago              
jqwjm4m4dkn5    \_ beta_solr3.1   bioatlas/ala-solrcloud:v0.1   solr-1    Shutdown        Shutdown 20 hours ago             
vz6jbpdn2w4x    \_ beta_solr3.1   bioatlas/ala-solrcloud:v0.1   solr-1    Shutdown        Shutdown 20 hours ago             
glqm5b9r7787    \_ beta_solr3.1   bioatlas/ala-solrcloud:v0.1   solr-1    Shutdown        Shutdown 9 days ago 
```




# Room for improvement:

- Find out how to check operation of the Solr nodes directly.

# Using the Solr admin interface
check - https://stackoverflow.com/questions/39674417/docker-connect-to-container-without-exposing-ports 