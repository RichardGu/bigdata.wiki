[This link has information on installing PySpark with Jupyter.](http://www.bogotobogo.com/Hadoop/BigData_hadoop_Apache_Spark_PySpark.php)

The current installation is on 192.168.1.103. This is the [job status link.](http://192.168.1.103:4040/jobs/)

## Install Cassandra Cluster on Ubuntu 16.04

`sudo service cassandra stop`<br/>
`sudo rm -rf /var/lib/cassandra/data/system/*`

### Update cassandra.yaml

`sudo nano /etc/cassandra/cassandra.yaml`<br/>
`. . .`<br/>
`cluster_name: 'CassandraDOCluster'`<br/>
`. . .`<br/>
`listen_address: your_server_ip`<br/>
`. . .`<br/>
`rpc_address: your_server_ip`<br/>
`. . .`<br/>
`endpoint_snitch: GossipingPropertyFileSnitch`<br/>
`. . .`<br/>

`seed_provider:`<br/>
  - `class_name: org.apache.cassandra.locator.SimpleSeedProvider`<br/>
    `parameters:`<br/>
         - `seeds: "your_server_ip,your_server_ip_2,...your_server_ip_n"`<br/>

### Restart Server
`sudo service cassandra restart` or `sudo cassandra -f` 

Here is a good [reference](https://www.digitalocean.com/community/tutorials/how-to-run-a-multi-node-cluster-database-with-cassandra-on-ubuntu-14-04) from Digital Ocean.
