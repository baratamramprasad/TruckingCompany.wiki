Welcome to the TruckingCompany wiki!

# Use Cases
#### 
     view the invoices as per access.
#### 
    Maintain 7 years of invoices.
####
   provide the role based access and authorization to access the system such that one organization can not see the data which is not relevant to it.


# Non -Functional requirements
* fault-tolerant
* high availability
* Global accessible system
* security.
* CI/CD
* Test Automation
* Performance Testing


# Assumptions 
* Invoices are created by external system.
* Scan Code generation for every invoice is done by external system.
* Truck Driver uses the Mobile APP to scan the code to read few meta data.
* Mobile APP sends the scanned Data to the system for update.

# CPU/Memory -Capacity Estimation(empirical calculation only)
  - 
  **_Note:- This is totally empirical calculation and it can be corrected based on bench-marking the application after it gets deployed.It is just ball-park estimation and may vary from actual need._**

# Design Considerations/Approaches
#### RDBMS vs NOSQL
     * The amount of data is not so big.
     * Data is static and structured.
     * 5000M records for 3 years.
     * High consistency is not required.
     * Only Read operation is needed.
     * Data streaming is useful/beneficial.

     Concluded that RDBMS is not needed and NOSQL will give us more flexible for higher scalability with minimum effort.
#### Postgres vs HDFS file system 
     * Postgress can be good fit considering its new features on Partitions/Sharding 
     * Easy integration with python or java.
     * Even though It can handle this amount of data , we do need to work a lot to make it fault-tolerant and maintain the partitions/replicas.
     * We shall need to handle the partitions in application code.

     I prefer HDFS file system as it can be streamed and processed in parallel with commodity H/W.It can be integrated with highly scaled spark jobs to meet faster computation.

#### Batch processing
     * Hadoop or spark can be used for batch processing.To optimize the network latency and File IO, we shall design the system to have data and batch job at same machine.
     * HDFS or basic Hadoop with Spark combination will keep the data and spark job to process the  data at same VM.
# Deployment considerations
* [see](https://databricks.com/blog/2014/01/21/spark-and-hadoop.html)
* [Different deployments](https://github.com/baratamramprasad/fastfoodchain/blob/master/architecture_diagram/SparkHadoop.png)
* I preferred the Spark/Yarn/HDFS deployement approach to keep the data and batch job at same machine.Hadoop map/reduce is slower than spark map/reduce.
  If we use Spark alone,then inmemory requirement will be high and expensive.Hence the both combination is preferred.
* [yarn resource tuning/planning](https://dzone.com/articles/apache-spark-on-yarn-resource-planning)

# Alternate Design Consideration:
  * Without HDFS files, we can directly pass the CSV data into spark for processing to get output.But it is not fault-tolerant cost effective approach.
  * [alternate design](https://github.com/baratamramprasad/fastfoodchain/blob/master/architecture_diagram/Alternate_HLD.png)
    

# Scope:
The following features/functionalities are not under the scope
* Generation of invoice  and scan code is not in this scope.
* Design of Mobile APP used by trucker is not in this scope.

# High Level Design
  - The following components are designed to compute forecast based on Data that is partitioned per Store as batch processing.
  #### Core-Components
  * Ingestion 
    It reads the CSV or input files and pushes the data into HDFS file system.It works as client for both  Yern and Spark clusters.It connects with HDFS system and ingests the data.It also creates the Batch jobs and triggers the Spark jobs.It pushes the data in Multi-threaded way.It is horizontally scalable. It takes the input as list of Data stores and the list files for the Store.let us keep 4 VMs for this process.
  * YARN/HDFS
    It shall be deployed at every Node of 20 VMs(capacity calculated in above section).Yarn shall be configured properly to give memory/CPU capacity for both YARN processes and actual Data.
  * SPARK 
    Spark Batch Jobs are defined to run the algorithms on the Data.Spark processed are deployed on every Node of 20 VMs.
  * [HLD Diagram](https://github.com/baratamramprasad/fastfoodchain/blob/master/HLD.png)
  * [Data Model Diagram](https://github.com/baratamramprasad/fastfoodchain/blob/master/architecture_diagram/ER_Diagram.png)



