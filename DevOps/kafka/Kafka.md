# Kafka Basics

## Problem and Solution
### Problem 
- Tight coupling: services call each other directly using HTTP.
  - If one service is down, the other service also be affected.
- Synchronous Execution: Services executes in linear fashion, step by step.
  - long-running service will block the execution of other services.
- Loss of data: If one service is down, data received will be lost. 
- Example: Order -> Payment -> Inventory -> Shipping

### Solution
- Use Kafka as a messaging system to decouple services. 
- enable asynchronous communication.
- Example:
  - Order -> Kafka Topic -> Payment
  - Payment -> Kafka Topic -> Inventory
  - Inventory -> Kafka Topic -> Shipping
- No need to wait for response.
- Fire and forget Model.

### Core Concepts
- Event: A record of something that happened in the system.
  - Example: Generates an events when user places an order, payment is made, inventory is updated, shipping is initiated.
- Producer: Which sends or publishes events to Topic.

### Topics: 
- Address where producer publish message and consumer consumes.
- Event stream: A sequence of related events.

### Partition
- In Kafka Topics splits into Partitions and which will be distributed among different brokers to achieve horizantal scalability and parallel processing.
  - Scalability : To support huge number of messages partitions will be distributed on different brokers/ servers. Which will reduce load on single broker.
  - Parallel Processing: More number of partition means More number of Parallel process can be handled.
- By Default published messages are assigned in Round Robin manner.

- Sticky Partitioning: When number of messages are published very quicky then producer will create batch and publish them to partitions.
  - Eg: If we have 3 partitions and 10 messages are published in quick succession, then first batch of 3 messages will be sent to partition 0, next batch of 3 messages will be sent to partition 1 and so on.
  - This perfomance improvement is called as Stick Partitioning. This is default behaviour of Kafka. 

- Properties:
  - linger.ms: Time to wait before sending batch of messages. Default: 0 ms (No wait)
  - partitioner.class=org.apache.kafka.clients.producer.RoundRobinPartitioner / RondRobinPartitioner.class.getName()
    - By default message will assigned to different partition while managing loan. But can be disabled by setting this property so that message will be RoundRobin manner.
  - batch.size: Number of messages to be sent in a batch. Default: 16384 bytes (16 KB)


### Offset
- Offset: Unique identifier for each message inside partition.
  - Generated sequentially, Not be reused.
  - Eg: Partition 0: offset 0,1,2,3,4 etc
  - Order is guaranteed only within partition (Not across partitions)


### Consumer: Reads events from Kafka.
- Consumer: Reads events from Kafka topic. Data read in low to high offset order within each partition.
- Consumer Group: A group of consumers that work together to read events from a topic.
  - Create multiple consumer groups to read same topic in parallel (separated using property - group.id)
- Consumer Offset: A pointer to the last read event in a partition. Consumers can commit their offsets to Kafka to keep track of their progress.
  - __consumer_offsets : A special internal topic that stores the committed offsets for each consumer group.
  - If consumer dies, it can resume reading from the last committed offset.
- Delivery Semantics: Stratergy to Delivery of messages to consumers(Default: at-least-once)
  - At-lease-once: A message is delivered to a consumer at least once. (Default)
    - Offsets are commited after message is processed. 
    - If processing goes wrong, message will be read again and processed again.
    - This can lead to duplicate processing of messages. Make sure processing is idempotent.
  - At-most-once: A message is delivered to a consumer at most once.
    - Offsets are commited as soon as message is read.
    - If processing goes wrong, message will be lost and not processed again.
  - Exactly-once: A message is delivered to a consumer exactly once.
    - Kafka to kafka: Use Kafka Streams API to process messages and commit offsets atomically.

### Kafka Message: A message is a record of data that is sent to a Kafka topic.
  - A message consists of a key, value, and metadata (such as timestamp and headers).
  - messages are immutable and stored for limited time (Default: 1 week)


![img.png](../img.png)

- Message key: A key that decides which partition a message should be sent to.
  - If no key / key = null : Kafka will use round-robin to distribute messages across partitions.
  - If key is provided, then Kafka will use hash of the key to determine the partition. This will ensure that all messages with the same key will be sent to the same partition. This is useful for maintaining order of messages with the same key.
- Message Value: The actual data that is being sent in the message.
- Compression Type: The algorithm used to compress the message data before sending it to Kafka.
  - Types: none, gzip, snappy, lz4, zstd | default: none
  - Which one to use : 
- Header: Optional metadata that can be included with a message, such as a content type or custom attributes.
- Partition + Offset: The partition and offset of a message, which uniquely identifies it within a topic.

- Serializer and deserializer: Kafka accepts and sends out data in Byte format, Thus data need to be serialized and deserialized.
  - Both key and value will be serialized and deserialized.
  - Data type should not change during serialization and deserialization. If required, create new topic.

- Kafka key hashing:
  - Process to determine the mapping of key to partition.
  - In default kafka uses murmur2 hashing algorithm to hash.
  - Formula: partition = hash(key) % number_of_partitions
  - targetPartition = Maths.abs(Utils.murmur2(keyBytes)) % ( numPartitions - 1 )

### Kafka Broker
- Kafka Broker (Bootstrap Server): A Kafka server that stores and serves messages to consumers.
- Kafka Cluster: A group of Kafka brokers that work together to provide high availability and scalability.
- Kafka broker discovery: When a producer or consumer connects to a kafka cluster, it discovers the available brokers.
  - Need to connect only broker and kafka client will discover other brokers in the cluster.
  - Each broker knows about all brokers in the cluster, topics and partitions.

![img_1.png](../img_1.png)


### Topic Replication
- Replication Factor: The number of copies of a topic's partitions that are stored across different brokers in the cluster.
- Leader Partition: The partition that is responsible for handling all read and write requests for a given partition. Each partition has one leader and zero or more followers.
- Follower Partition: A partition that replicates the data from the leader partition. Followers do not handle read or write requests, but they can take over as the leader if the current leader fails.
  - Kafka prodcuer can only write to the leader partition.
  - Kafka consumer by default reads from leader partition. But can be configured to read from follower partition as well.
- ISR (In-Sync Replicas): The set of replicas that are fully caught up with the leader partition and are eligible to become the leader if the current leader fails.
  - Unclean Leader Election: A situation where a follower that is not fully caught up with the leader is elected as the new leader. This can lead to data loss and is generally avoided in production environments.


### producer acknowledgment
- acks = 0 
  - Prodcuer will not wait for any acknowledgment from the broker.
- acks = 1
  - Producer will wait for acknowledgment from the leader partition only.
- acks = all / -1
  - Producer will wait for acknowledgment from leader partition and all in-sync replicas (ISRs) before considering the message as successfully sent.

### Zookeeper -
- Zookeeper in distributed coordination service that helps manage and coordinate distributed systems. It provides a centralized service for maintaining configuration information, naming, providing distributed synchronization, and group services.
- Post kafka 2.8, zookeeper is no longer required for kafka cluster management. Kafka has its own built-in consensus mechanism called KRaft (Kafka Raft) that replaces the need for zookeeper.
- Kafka 4.0 will remove zookeeper support completely.

- Event Stream: A sequence of events that are related to each other.
- Event-Driven Architecture: A software architecture pattern that uses events to trigger and communicate between decoupled services. 


### Sample Publisher & Consumer Code
```
package com.kafka.demo;

import org.apache.kafka.clients.producer.Callback;
import org.apache.kafka.clients.producer.KafkaProducer;
import org.apache.kafka.clients.producer.ProducerRecord;
import org.apache.kafka.clients.producer.RecordMetadata;
import org.apache.kafka.common.serialization.StringSerializer;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.time.Duration;
import java.util.Properties;

public class ProducerDemo {
    
    private static final Logger log = LoggerFactory.getLogger(ProducerDemo.class.getSimpleName());
    static void main() throws InterruptedException {
        
        Properties properties = new Properties();
        // Connect to localhost
        properties.setProperty("bootstrap.servers", "127.0.0.1:9092");
        // Connect to remote server
//        properties.setProperty("bootstrap.servers", "test");
//        properties.setProperty("security.protocol", "test");
//        properties.setProperty("sasl.jaas.config", "test");
//        properties.setProperty("sasl.mechanism", "test");
        properties.setProperty("key.serializer", StringSerializer.class.getName());
        properties.setProperty("value.serializer", StringSerializer.class.getName());
        properties.setProperty("batch.size", "5");
        KafkaProducer<String,String> producer = new KafkaProducer<>(properties);
        String topic = "demo_topic";

        // Basic Demo
        ProducerRecord<String,String> record = new ProducerRecord<>(topic,"Test Message without key");
        producer.send(record);

        // Demonstrate Batch messages , Sticky Partitioning, message with key
        for(int j=0; j <=3; j++){
            Thread.sleep(Duration.ofSeconds(5).toMillis());
            for(int i=0;i <=10; i++){
                publish(topic,i, producer);
            }
        }
        
        // tell producer to send all data and block until done
        producer.flush();
        // flush and close the producer
        producer.close();
    }

    private static void publish(String topic,int i, KafkaProducer<String, String> producer) {
        String key = "id_" + i;
        String message = "Hello word "+ i;

        ProducerRecord<String,String> record = new ProducerRecord<>(topic,key,message);
        producer.send(record, new Callback() {
            @Override
            public void onCompletion(RecordMetadata metadata, Exception exception) {
                if (exception == null) {
                    log.info(" Key:" + key + "| Message: " + message
                            + "| Partition: " + metadata.partition() +  "| Offset: " + metadata.offset());
                } else {
                    log.error("Error while producing", exception);
                }
            }
        });
    }
}

```


# Apache Kafka Interview Notes & Quick Reference

1. **How does Kafka guarantee message ordering?**
  * **Answer:** Kafka guarantees strict ordering **only within a single partition**, not across an entire topic. Publishing related messages with the same **Message Key** routes them to the same partition.
2. **What is the role of a Consumer Group, and what happens if consumers outnumber partitions?**
  * **Answer:** A Consumer Group splits the work of reading a topic in parallel, where each partition is read by only one consumer in that group. If consumers outnumber partitions, the **extra consumers remain idle** as standby backups.
3. **How does Kafka prevent data loss if a broker crashes?**
  * **Answer:** Through **Partition Replication**. Each partition has one Leader and multiple Followers on other brokers. If the Leader crashes, an In-Sync Replica (ISR) automatically becomes the new Leader.
4. **What is the difference between `acks=0`, `acks=1`, and `acks=all`?**
  * **Answer:** They control producer durability:
    * `acks=0`: Fire-and-forget (fastest, risk of data loss).
    * `acks=1`: Leader confirms write before replying (balanced, minor risk if Leader crashes before replicating).
    * `acks=all`: Leader and all In-Sync Replicas confirm write (safest, highest latency).
5. **How does Kafka achieve such high throughput compared to traditional brokers?**
  * **Answer:** Through **Sequential Disk I/O** (appending to logs instead of random disk seeks) and **Zero-Copy (`sendfile`)**, which transfers data directly from disk cache to the network socket without copying it into application memory.

---

## 5. RabbitMQ vs. Kafka: When to Use What

| Feature | Apache Kafka | RabbitMQ |
| :--- | :--- | :--- |
| **Core Model** | Distributed commit log (pull-based) | Traditional message broker (push-based) |
| **Message Retention** | Keeps messages for a set time (days/weeks) even after reading | Deletes messages immediately after consumer acknowledgment |
| **Throughput** | Massive (millions of messages/sec) | Moderate to high (tens of thousands/sec) |
| **Routing Logic** | Simple (by topic and partition key) | Complex (exchanges, wildcards, headers, priority queues) |

* **Use Kafka when:** You need high-throughput event streaming, real-time analytics, log aggregation, or the ability to **replay past messages** for multiple independent consumers.
* **Use RabbitMQ when:** You need complex message routing, per-message priority queues, delayed retries, or simple background task queues where messages disappear once processed.


