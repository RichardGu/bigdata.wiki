[Kafka by NYTimes](https://www.confluent.io/blog/publishing-apache-kafka-new-york-times/)
[纽约时报Kafka架构实战](https://juejin.im/entry/59e95efd51882578c6738ae8)

I followed [this link](https://www.confluent.io/blog/kafka-connect-cassandra-sink-the-perfect-match/) to install Kafka. Confluent installation is on 192.168.1.102. 

### Confluent Platform Installed on 192.168.1.105

Create table in Cassandra:
`create table orders (id int, created varchar, product varchar, qty int, price float, PRIMARY KEY (id, created))`
`WITH CLUSTERING ORDER BY (created asc);`

Edit conf/cassandra-sink.properties:
`name=cassandra-sink-orders`
`connector.class=com.datamountaineer.streamreactor.connect.cassandra.sink.CassandraSinkConnector`
`tasks.max=1`
`topics=orders-topic`
`connect.cassandra.kcql=INSERT INTO orders SELECT * FROM orders-topic`
`connect.cassandra.port=9042`
`connect.cassandra.key.space=demo`
`connect.cassandra.contact.points=localhost`
`connect.cassandra.username=cassandra`
`connect.cassandra.password=cassandra`

Create kafka-cassandra sink connector:
`bin/connect-cli create cassandra-sink-orders < conf/cassandra-sink.properties`

Test sink-connect:
`./bin/kafka-avro-console-producer --broker-list localhost:9092 --topic orders-topic2 --property value.schema='{"type":"record","name":"myrecord","fields":[{"name":"id","type":"int"},{"name":"created","type":"string"},{"name":"product","type":"string"},{"name":"price","type":"double"}, {"name":"qty", "type":"int"}]}'`
`{"id": 1, "created": "2016-05-06 13:53:00", "product": "OP-DAX-P-20150201-95.7", "price": 94.2, "qty":100}`
`{"id": 2, "created": "2016-05-06 13:54:00", "product": "OP-DAX-C-20150201-100", "price": 99.5, "qty":100}`