# 16S (dr 632)  
Testing, an updated version of this dataset

## Beginning-state
**The dr-view**
- https://collections.biodiversitydata.se/public/showDataResource/dr632
- Number of records: 11'387 

**The dr-view**
- https://collections.biodiversitydata.se/public/show/co125
- Number of records: 0/zero


## Ma.Pr uploaded new data 2022-09-16
- version 1.7 , see 'Change summary'
- https://www.gbif.se/ipt/resource?r=sbdi-asv-3 

# Biocache
## (1) Steps-in-biocache
Test ingest

- Test this approach
- -> https://github.com/AtlasOfLivingAustralia/documentation/wiki/Data-management#in-case-of-a-small-dataresource---50-000-records 
- which is `ingest –dr <dataresource_id>` = `ingest -dr dr632`


## End-state
- fill in the 'Number of records' 

**The dr-view**
- https://collections.biodiversitydata.se/public/showDataResource/dr632
- Number of records: 11'387 

**The dr-view**
- https://collections.biodiversitydata.se/public/show/co125
- Number of records: 0/zero

## (2) Steps-in-biocache
- test (A) `delete-records -dr dr?` and (b) ingest

- Test this approach
- -> https://github.com/AtlasOfLivingAustralia/documentation/wiki/Data-management#in-case-of-a-small-dataresource---50-000-records 
- which is `ingest –dr <dataresource_id>` = `ingest -dr dr632`

1. `delete-records -dr dr632` -> status = **NOT-OK**
2. `load dr632`               -> status = OK
3. `process -dr dr632`        -> status = OK 
4. `sample -dr dr632`         -> status = OK 
5. (1) `index  -dr dr632`     -> status = **NOT OK - first attempt**
6. (2) `index  -dr dr632`     -> status = OK - second attempt


## End-state
- fill in the 'Number of records' 

**The dr-view**
- https://collections.biodiversitydata.se/public/showDataResource/dr632
- Number of records:

**The dr-view**
- https://collections.biodiversitydata.se/public/show/co125
- Number of records:



# Verification
- verify by (KTH-2013-Baltic-16S)  https://collections.biodiversitydata.se/ws/lookup/inst/KTH/coll/KTH-2013-Baltic-16S 
