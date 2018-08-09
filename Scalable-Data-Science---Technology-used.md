# 1. Data Storage Solution

![Data storage solutions](https://github.com/haianhgcs/KnowledgeCollection/blob/master/Wiki/images/Tech2.PNG "data storage solutions")

# 2. ApacheSpark and how it supports the data scientist
When we talk about **ApacheSpark**, we talk about a **Java Virtual Machine**. The underlying execution engine in **ApacheSpark** is written in it's color, a JVM compatible programming language. 

![Data storage solutions](https://github.com/haianhgcs/KnowledgeCollection/blob/master/Wiki/images/Fun2.PNG "data storage solutions")

Let's consider your data analysis application is running on a single JVM, and therefore is limited to the resources a single node provides. 

![Data storage solutions](https://github.com/haianhgcs/KnowledgeCollection/blob/master/Wiki/images/Fun3.PNG "data storage solutions")

If we want to use large compute clusters but still don't want to take care of parallelizing our programs, ApacheSpark kicks in. Let's turn our single node JVM application into a so called driver program which is not involved in any computations anymore, but only managing remote Compute Nodes. We call those Compute Nodes the Worker Nodes. And those remote Compute Nodes at JVM is running, and they are responsible for executing your parallel version of your analytics workflow.

![Data storage solutions](https://github.com/haianhgcs/KnowledgeCollection/blob/master/Wiki/images/Fun4.PNG "data storage solutions")

Of course, multiple JVM instances can be started on the Worker Nodes. As a rule of thumb, one JVM per available CPU core. 

![Data storage solutions](https://github.com/haianhgcs/KnowledgeCollection/blob/master/Wiki/images/Fun5.PNG "data storage solutions")

Consider a cluster with 100 nodes, 4 CPU's per node, 16 CPU cores per CPU and 4 hyper-threads per core. What is the maximum possible number of simultaneously running parallel threads?
Note that a hyper-thread (also called instruction pipeline) of a modern CPU to an operating system appears like a CPU core. Therefore a hyper-thread can be seen as a virtual CPU core

Answer: 25600 = 100 nodes * 4 CPU's per node * 16 CPU cores per CPU * 4 hyper-threads per core

Since the driver only talks to multiple remote JVM's it basically doesn't matter on which Worker Node it resides. 

![Data storage solutions](https://github.com/haianhgcs/KnowledgeCollection/blob/master/Wiki/images/Fun6.PNG "")

But what about the data? Doesn't it matter that the data resides? 

![Data storage solutions](https://github.com/haianhgcs/KnowledgeCollection/blob/master/Wiki/images/Fun7.PNG "data storage solutions")

Basically there are two options for attaching to an ApacheSpark cluster. The simplest one is using an off node storage approach, where the third system is attached to the cluster using a fast network connection. 

![Data storage solutions](https://github.com/haianhgcs/KnowledgeCollection/blob/master/Wiki/images/Fun8.PNG){:height="368px" width="825px"}

In case high out bandwidth is needed a certain type of network technology called switching fabric is used which guarantees the maximum network performance between the storage system and the worker nodes. In this course, we will only use this topology. But there's another option. You can simply attach hard drives directly to the worker nodes. 

![Data storage solutions](https://github.com/haianhgcs/KnowledgeCollection/blob/master/Wiki/images/Fun9.PNG){:height="368px" width="825px"}

This is called the JBOD approach, **Just a Bunch Of Discs**, or sometimes this approach is called **directly attached storage** 

In order to retrieve the combined storage capacity of all disks as one large virtual file system, we have to add a software component to the cluster. This component is called **HDFS** which stands for **Hadoop Distributed File System** 

Note that HDFS is not compliant. You can't mount it to an operating systems, file system tree. In contrast, rest API's are used to interact with this file system, but there's also a command line lined. 

Let's consider a file, too big to fit on a single disk. What we have to do then is divide it in equal size chunks and distribute them over the physical disks. This is where HDFS comes into play. 

![Data storage solutions](https://github.com/haianhgcs/KnowledgeCollection/blob/master/Wiki/images/Fun10.PNG)

HDFS creates a virtual view on top of those chunks so that it can be treated as a single large file spanning the whole cluster. 

![Data storage solutions](https://github.com/haianhgcs/KnowledgeCollection/blob/master/Wiki/images/Fun11.PNG)

# Resilient Distributed Dataset (RDD)
One advantage of the technology is data locality. Since HDFS is aware of the location of individual chunks of the file, computations can be done in parallel using CPU's residing on the same physical worker node. The central first class citizen in the ApacheSpark is the so called Resilient Distributed Dataset RDD. 
* **Distributed, imputable collection of data**. RDDs can be typed so for example only containing strings or double values
* **Created from HDFS, ObjectStore, Cloudant NoSQL, dashDB SQL, simple files, ...**
* **In-memory, but spillable to disk** - Once an RDD is created, it resides distributed in the main memory of the different worker nodes. When the aggregated main memory of all the worker nodes is not sufficient, then data gets split to disk.
* **RDDs are lazy** - That means only if the data is really needed for a certain computation, it is read from the underlying storage system, otherwise not. 

Let's have a look at ApacheSpark from a developer's perspective. We use the IBM Data Scientist Workbench, also called DSX, which is tightly connected to IBM BLuemix so all store services, for instance, running in BLuemix are accessible from DSX. DSX is basically an ApacheSpark as a service, that's a user interface based on the so called Jupiter Notebooks which you can see here. 

![Data storage solutions](https://github.com/haianhgcs/KnowledgeCollection/blob/master/Wiki/images/Fun12.PNG)

Let's create an RDD using Python. The spark context available in the SC variable can be used to create RDDs from any type of source including lists and arrays which in most cases only make sense for demo purposes. But best in the play button, the code in the selected frame gets executed. 
* Now we have created an RDD from a list of integers ranging from zero to 99. This RDD is lazy. Unless we execute a function on the RDD API, nothing will happen on the ApacheSpark cluster. 
* Let's call the count function. This triggers the execution of a spark trip which gets divided into individual spark tasks. Those spark tasks are executed in parallel on the cluster using this spark executor JVMs. Now let's look at the first ten elements of this RDD. As expected, we get a list from 0 to 9. 
* Finally, we copy the complete contents of the list to the local ApacheSpark driver JVM using the collect function. Note that you should do this only for very small RDDs, otherwise your driver JVM will crash with an out of memory error. 

![Data storage solutions](https://github.com/haianhgcs/KnowledgeCollection/blob/master/Wiki/images/Fun13.PNG)

## Summary
* ApacheSpark programs are implicitly parallel. Other programming becomes easy when using ApacheSpark because when using the RDD API you simply can't write non parallel programs. 
* Same coe can process 1 KB or 1PB - It doesn't matter how much data you process, the program always stays the same. 
* RDD central API - RDD provides the central API for achieving this. 
* Data and task distribution transparent - You don't have to worry about data and task distribution. ApacheSpark will handle this for you. 

Fortunately using ApacheSpark neither forces you to use a JVM language like Scaler of Java. You can also use Python or R. Let's discuss the advantages and disadvantages for the different options 