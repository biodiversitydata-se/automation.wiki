# Proof-of-concept 
- Date: 2022-08-30
- Nodes: on the manager-node and on the cassandra-node (not on all 4 cassandra-nodes)

# on the manager-node
- start the biocache with `/docker/etc/biocachebackend/run_biocache.sh`
- upload 3 'dr':s (where: on the manager-node
- `biocache> load dr7,dr25,dr29`

**Verify the upload**
- on the cassandra-node,
- - log into the cassandra-container

Command: `cqlsh -e "expand on; use occ; select rowkey from occ limit 2" `
Response 
```  Row 1
--------+--------------------------------------
 rowkey | a3d639b0-98a1-45d8-a889-f56615881101

@ Row 2
--------+--------------------------------------
 rowkey | 0e666501-4588-4fc7-9502-908578b5ce1d

```

the rowkey is the uuid

# On the C