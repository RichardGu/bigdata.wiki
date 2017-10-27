[This link has information on installing PySpark with Jupyter.](http://www.bogotobogo.com/Hadoop/BigData_hadoop_Apache_Spark_PySpark.php)

The current installation is on 192.168.1.103. This is the [job status link.](http://192.168.1.103:4040/jobs/)

## Install Cassandra Cluster on Ubuntu 16.04

`sudo service cassandra stop`<br />
`sudo rm -rf /var/lib/cassandra/data/system/*`

### Update cassandra.yaml

`sudo nano /etc/cassandra/cassandra.yaml`
`. . .`
`cluster_name: 'CassandraDOCluster'`
`. . .`
`seed_provider:`
  `- class_name: org.apache.cassandra.locator.SimpleSeedProvider`
    `parameters:`
         `- seeds: "your_server_ip,your_server_ip_2,...your_server_ip_n"`
`. . .`
`listen_address: your_server_ip`
`. . .`
`rpc_address: your_server_ip`
`. . .`
`endpoint_snitch: GossipingPropertyFileSnitch`
`. . .`