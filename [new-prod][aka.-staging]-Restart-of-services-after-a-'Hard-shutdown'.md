# Restart of the services after a shutdown/'hard shutdown'
2022-08-25

- contact with the support-unit at the cloud-provider
- mindful of the mtu ; 1450 and not 1500 (2022-08-23)
- here we are using 'nagios' as the tool to detect 'Errors'/'Warnings' (not installed 'portainer' yet)

## Pre-req:
- Login to the web-admin interface 
- Overview of instances, here you can see all your machines

## Start the machines in order : first 6 machines (out of 18, see the web-admin) 
- start with 6 machines:

1. cloud-provider: web admin
2. checkbox for these 6 machines : access-1, access-2 and nagios +  manager-1, manager-2 and manager-3
3. start


### The manager-machines
- The 3 manager-machines are managers in the docker-swarm
- docker-daemon should be running
- 'GlusterFS' should be running


### verify-1  - check the GlusterFS
Log-in to Manager-1   

####  Check the GlusterFS
- info -> [Check the GlusterFS ](https://www.gluster.org/)
- Troubleshoot GlusteFS
- become root (`sudo -i`) - able to run the below commands

Some 'gluster-commands'
- `gluster peer help`


- root@uat-manager-1:~# **gluster volume status all**

```
root@uat-manager-1:~# gluster volume status all
Status of volume: docker
Gluster process                             TCP Port  RDMA Port  Online  Pid
------------------------------------------------------------------------------
Brick uat-manager-1:/export/docker/gluster  50940     0          Y       1210 
Brick uat-manager-2:/export/docker/gluster  57957     0          Y       1198 
Brick uat-manager-3:/export/docker/gluster  55586     0          Y       1209 
Self-heal Daemon on localhost               N/A       N/A        Y       1239 
Self-heal Daemon on uat-manager-2           N/A       N/A        Y       1249 
Self-heal Daemon on uat-manager-3           N/A       N/A        Y       1270 
 
Task Status of Volume docker
------------------------------------------------------------------------------
There are no active volume tasks
```

- root@uat-manager-1:~# **gluster peer status** 
```
root@uat-manager-1:~# gluster peer status
Number of Peers: 2

Hostname: uat-manager-2
Uuid: e5e077bb-a278-4533-8ed1-864bdd79a88e
State: Peer in Cluster (Connected)

Hostname: uat-manager-3
Uuid: bedc25c2-12bf-452a-97fc-2d23f2c4bc68
State: Peer in Cluster (Connected)
root@uat-manager-1:~
```

to dig deeper, run : `gluster volume status all detail`

```
root@uat-manager-1:~# gluster volume status all detail
Status of volume: docker
------------------------------------------------------------------------------
Brick                : Brick uat-manager-1:/export/docker/gluster
TCP Port             : 50940               
RDMA Port            : 0                   
Online               : Y                   
Pid                  : 1210                
File System          : xfs                 
Device               : /dev/mapper/vg_docker-tlv_docker
Mount Options        : rw,relatime,attr2,inode64,logbufs=8,logbsize=32k,sunit=1024,swidth=1024,noquota
Inode Size           : 512                 
Disk Space Free      : 309.3GB             
Total Disk Space     : 795.6GB             
Inode Count          : 417333248           
Free Inodes          : 412149714           
------------------------------------------------------------------------------
Brick                : Brick uat-manager-2:/export/docker/gluster
TCP Port             : 57957               
RDMA Port            : 0                   
Online               : Y                   
Pid                  : 1198                
File System          : xfs                 
Device               : /dev/mapper/vg_docker-tlv_docker
Mount Options        : rw,relatime,attr2,inode64,logbufs=8,logbsize=32k,sunit=1024,swidth=1024,noquota
Inode Size           : 512                 
Disk Space Free      : 309.3GB             
Total Disk Space     : 795.6GB             
Inode Count          : 417333248           
Free Inodes          : 412149714           
------------------------------------------------------------------------------
Brick                : Brick uat-manager-3:/export/docker/gluster
TCP Port             : 55586               
RDMA Port            : 0                   
Online               : Y                   
Pid                  : 1209                
File System          : xfs                 
Device               : /dev/mapper/vg_docker-tlv_docker
Mount Options        : rw,relatime,attr2,inode64,logbufs=8,logbsize=32k,sunit=1024,swidth=1024,noquota
Inode Size           : 512                 
Disk Space Free      : 309.3GB             
Total Disk Space     : 795.6GB             
Inode Count          : 417333248           
Free Inodes          : 412149715         
```

### verify-2 - check memory consumption and disks
- check the memory-consumption on; manager-1, manager-2 and manager-3 
- run `free -h`

start 'nagios' check if there are problems 
- spotted problems are that manager-2 and manager-3 have not mounted the `/docker`-volume

solve the `/docker`-volume problem
- log into manager-2 - check `cat /etc/fstab` - relies on manager-1 - run `sudo mount -a`
- log into manager-3 - check `cat /etc/fstab` - relies on manager-1 - run `sudo mount -a`

verify the solution
- run `df -h` on manager-2 ('uat-manager-1:/docker -> /docker') 
- run `df -h` on manager-2
- check 'nagios' - takes a little bit of time


## Start the rest of the machines
- start the rest of the machines
- the 'uat-connect' is running our VPN.

1. cloud-provider: web admin
2. checkbox for the rest of the  machines 
3. start

### verify-all - check if all services are up and running
This document specifies all services that should be up an running
- /ansible/staging 

**Check which services are actually running**
- from manager-1
- run `docker service ls' - check if all the services are there
- run `docker service ps <service>` - 
- run `docker stats` on chose machines

Check the species-list and compare with the prod-environment
- https://lists.biodiversitydata.se/ 

