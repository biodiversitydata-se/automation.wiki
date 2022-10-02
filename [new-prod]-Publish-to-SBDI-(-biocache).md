# Proof-of-concept: Test with 1 record
- Date: 2022-08-30
- Using only  (1) the manager-1 (biocache>load) and (2) the cassandra-1  (biocache-commands) 
- Test:  on a single record where the uuid is  'a3d639b0-98a1-45d8-a889-f56615881101'

## on the manager-node
- start  biocache in the container with: 
  - `/docker/etc/biocachebackend/run_biocache.sh`
  - `root@b8ba52077087:/# biocache`
- upload the following 3 datasets
- (1) Load: `biocache> load dr7,dr25,dr29`

**Verify the biocache load-command**
- on the cassandra-node,
- log into the cassandra-container (`docker exec -it container-name bash`)

**Command:** `cqlsh -e "expand on; use occ; select rowkey from occ limit 2" `

```  
@ Row 1
--------+--------------------------------------
 rowkey | a3d639b0-98a1-45d8-a889-f56615881101

@ Row 2
--------+--------------------------------------
 rowkey | 0e666501-4588-4fc7-9502-908578b5ce1d

```

the rowkey is the uuid. In this example  we use the uuid = 'a3d639b0-98a1-45d8-a889-f56615881101' 

## on cassandra-node (cassandra-1)
- start  biocache in the container with: `/docker_local/etc/biocachebackend/run_biocache_local.sh`
- using the uuid = 'a3d639b0-98a1-45d8-a889-f56615881101' 
- (1) process-single: `biocache> process-single a3d639b0-98a1-45d8-a889-f56615881101`
- workaround : need to create a file to store the uuid-id 
  - root@0c626cecb503:/tmp# `echo a3d639b0-98a1-45d8-a889-f56615881101 > uuid.txt` 
- (2) sample: `biocache> sample -rf /tmp/uuid.txt`
- (3) index: `biocache> index -rf /tmp/uuid.txt`



*********
# Proof-of-concept: Test with all the records (node)

## on the manager-node
- biocache>load has already been executed

## On cassandra-1
1. biocache> process-local-node
2. biocache> sample-local-node  
5. biocache> index-local-node
6. Perhaps:  biocache> update-attribution 


### Step-2 : Previous errors when running 
- breaks when processing the intersection, 
- Verify -on the  manager-node -> `ls -ali /docker/var/volumes/spatial/data_spatialservice/intersect/batch`

*********
# Proof-of-concept: Molecular data 

## only 16S is visible
- 16S data from: Diversity of Pico
- https://collections.biodiversitydata.se/ws/dataResource/dr632 | dr632

1. first time:biocache  `delete-records -dr dr632` 
2. 'Error -> `SolrException: Could not find a healthy node to handle the request., retry? 5`

Fix the error: stop and start 'solrcloud'

- after the restart of the solrcloud
4. Second-time:biocache>  `delete-records -dr dr632` 
5. 'Error'

# Questions:
- [2022-10-02] why is only 16S visible (and not 18S ?)


# Appendix: troubleshooting biocache
- https://confluence.csiro.au/display/CIU/Process+overview+and+issues 

1. docker stack ls -> 'solrcloud' (name of the service) 
2. Stop the 'solrcloud' - `/opt/sbdi/bin/stop_docker_app solrcloud`
```
@uat-manager-1:~$ /opt/sbdi/bin/stop_docker_app solrcloud
uat-manager-1::stop_docker_app: INFO - Removing docker swarm stack solrcloud
Removing service solrcloud_solr1
Removing service solrcloud_solr2
Removing service solrcloud_solr3
Removing service solrcloud_solr4
Removing service solrcloud_zookeeper1
Removing service solrcloud_zookeeper2
Removing service solrcloud_zookeeper3
uat-manager-1::stop_docker_app: INFO - Removed docker swarm stack solrcloud - OK
```
3. Start the 'solrcloud' - `/opt/sbdi/bin/start_docker_app solrcloud`
```
....
Creating service solrcloud_zookeeper1
Creating service solrcloud_zookeeper2
Creating service solrcloud_zookeeper3
Creating service solrcloud_solr1
Creating service solrcloud_solr2
Creating service solrcloud_solr3
Creating service solrcloud_solr4
uat-manager-1::start_docker_app: INFO - Deployed docker application (i.e. swarm stack): solrcloud - OK
```
 

# Appendix

## Appendix; Verify the records - dr7, dr25 and dr29
1. https://collections.biodiversitydata.se/public/showDataResource/dr7
2. https://collections.biodiversitydata.se/public/showDataResource/dr25
3. https://collections.biodiversitydata.se/public/showDataResource/dr29


## Appendix: Cassandra 'cqlsh'-commands 
- truncate everything 

```
cqlsh> truncate occ.occ;
cqlsh> select count(*)  from occ.occ;

cqlsh> truncate occ.qid;
cqlsh> truncat occ.dellog;
cqlsh> truncate occ.dellog;
cqlsh> truncate occ.outliers;
cqlsh> truncate occ.occ_uuid;
cqlsh> truncate occ.occ_duplicates;
cqlsh> truncate occ.upload;
cqlsh> truncate  occ.loc_new;
cqlsh> truncate occ.taxon;
cqlsh>
cqlsh> truncate occ.queryassert
```