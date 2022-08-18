# Solr
- https://solr.apache.org/ 


# Reported 

## 2022-08-18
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


# Problem - Solr seems to be down
- [old-prod], bas-main

We identify Solr containers with:

```
ubuntu@bas-main:~$ docker service ls | grep solrcloud
xfe4rcdynijc   beta_solr1                replicated   1/1        bioatlas/ala-solrcloud:v0.1                           
oi45lj5g9p1t   beta_solr2                replicated   1/1        bioatlas/ala-solrcloud:v0.1                           
0ezqo9t4diq5   beta_solr3                replicated   1/1        bioatlas/ala-solrcloud:v0.1                           
z745ywqiepyj   beta_solr4                replicated   1/1        bioatlas/ala-solrcloud:v0.1

```

Indicators

- Not much memory is used on the hosts where the Solr containers are running
- (The opposite could probably also be true.)


Like:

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

- A number of restarts detected

Like:
ubuntu@bas-main:~$ docker service ps xfe4rcdynijc
ID             NAME               IMAGE                         NODE      DESIRED STATE   CURRENT STATE           ERROR     PORTS
hy1wr1z7yk52   beta_solr1.1       bioatlas/ala-solrcloud:v0.1   solr-1    Running         Running 16 hours ago              
migl33nesfou    \_ beta_solr1.1   bioatlas/ala-solrcloud:v0.1   solr-1    Shutdown        Shutdown 16 hours ago             
dnj6cd1hlysm    \_ beta_solr1.1   bioatlas/ala-solrcloud:v0.1   solr-1    Shutdown        Shutdown 17 hours ago             
p4h21herakvd    \_ beta_solr1.1   bioatlas/ala-solrcloud:v0.1   solr-1    Shutdown        Shutdown 9 days ago               


Compared to:
ubuntu@bas-main:~$ docker service ps oi45lj5g9p1t
ID             NAME           IMAGE                         NODE      DESIRED STATE   CURRENT STATE         ERROR     PORTS
lybf08w1q8uw   beta_solr2.1   bioatlas/ala-solrcloud:v0.1   solr-2    Running         Running 3 weeks ago             


Action taken:

(Reload Solar containers)

ubuntu@bas-main:~$ docker service update --force 0ezqo9t4diq5

ubuntu@bas-main:~$ docker service update --force xfe4rcdynijc



Room for improvement:

- Find out how to check operaiton of Solr nodes directly.