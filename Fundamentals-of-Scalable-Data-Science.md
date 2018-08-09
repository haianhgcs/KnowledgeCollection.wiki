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

# 3. Programming Language options on ApacheSpark
Which one is right for you?
Such discussions are less prominent among data scientists. The general understanding is that R and Python are the languages at present, and Scala and Julia are the languages of the future. 

![Programming language](https://github.com/haianhgcs/KnowledgeCollection/blob/master/Wiki/images/Fun14.PNG)

The prefered framework is ApacheSpark, a framework already used in this course. So let's have a look at the programming language options and why we have chosen Python for this course. 
ApacheSpark is a fast and general engine for big data processing with built in modules for streaming, SQL, machine learning, and graph processing. 

![Programming language](https://github.com/haianhgcs/KnowledgeCollection/blob/master/Wiki/images/Fun15.PNG)

## ApacheSpark...
* Is implemeneted in Scala
* Runs on top of the JVM (java virtual machine)
* Data processing programs can be implemented in:
    * Java
    * Scala
    * Python
    * R

So with ApacheSpark, we generally have the choice among the most prominent languages R and Python. 
So let's have a brief look at each option and provide you with some support for such decisions in the future. 
### Scala
* Scala is the defector standard when it comes to ApacheSpark. 
* Every ApacheSpark API is supported in Scala. And Scala code normally runs faster than all other options. 

Let's see what our first example looks like when using Scala, instead of Python. Remember that the example just invokes basic functions on the RDD API. 

Once again we creat an RBD, a resilient distributive data set. In Scala you have to use the val key work, which tells tally that a constant variable is defined. In a SpacheSpark, RBD is used in the same was the sc object us used in Python. SC stands for Spark Context and it is used to create an oddity from an array or any other supported data source. And here is the main synthetic difference between the two languages. In Scala, the generation of an array ranging from 0 to 100 looks a bit different than in Python. Let's run the code. Since Spark uses lazy evaluation this doesn't take long. Now, we count the number of elements. Rdd.count gives back the value of 100 as answer. There are 100 elements in the array. Rdd.take with a parameter of 10 to just take the first 10 elements. Or rdd.collect to copy the whole contents of this rdd to the Spark driver. 

![Programming language](https://github.com/haianhgcs/KnowledgeCollection/blob/master/Wiki/images/Fun16.PNG)

Until now, everything looks quite similar. The difference becomes more noticeable when you use external libraries like Num Py, which provide Python with powerful access to matrix and vector operations, which is lacking in ApacheSpark. This is beyond the scope of this topic. 

### Java
* Not a Data Science programming language because of the overhead of Java syntax. 
* when using ApacheSpark the same complete set of API is available for Java as it is for Scala
* De-factor standard in Enterprise IT. So if you are not in academic research of blocking for strata you most probably will have to use the Java on some point or another. 
* Finally, Java is the programming language of Hadoop which cause the de-factor standard for big data processing before ApacheSpark back came into play. 

So let's see our simple example and how to implement it in Java. We are in an Eclipse environment. For our Java application, the first thing to do is creating a new class. Within the class, we actually create a Spark configuration, which can be used to create a Spark context. 

![Programming language](https://github.com/haianhgcs/KnowledgeCollection/blob/master/Wiki/images/Fun17.PNG)

### R
* R is THE Data Science programming language. 
* Only subset of ApacheSpark API is available
* De-factor standard in academic research
* >8000 add-on packages available
* R has awesome plotting and charting libraries, which are simply outstanding. 
* Slow. But R is one of the slowest programming languages I've ever seen. As long as you're using R only to execute computations on ApacheSpark this won't be a problem. But as soon as you mix and match local and parallel computations, you will notice the limitations of the language. 
Whenever data is copied from the cluster back to the driver (in this case an R script) and data processing is taking place locally using R libraries you might encounter performance problems

Once again let's create a new notebook in the IBM data science experience tool. 
![Programming language](https://github.com/haianhgcs/KnowledgeCollection/blob/master/Wiki/images/Fun18.PNG)

### Python
You have already seen the Python example in the IBM Data Science Workbench. Let me highlight a few more reasons as to why we have chosen Python for the course and why it is the preferred language for data scientists.
* Python is nearly as widely used in Data Science as R. But, from a developers point of view, Python is much more common, and, in case you neither know Python, or R, you will have an easier learning Python than R. The same holds for Skyler in Java, with the additional disadvantage that, among Data Scientists, those languages are less widely used. 
* Only subset of ApacheSpark API is avaialble - Again, not all APIs of ApacheSpark have bindings for Python, but for this course, this will not limit us. 
* Nice plotting and charting but R is better here - Python has a very nice plotting library called matplotlib, which we are going to use. But it can't compete with the plotting capabilities you find in R. 
* Can get slow - Python is an interpreted language and that can get slow sometimes, especially when used in conjunction with ApacheSpark since a lot of inter-process memory copying is taking place. 

### Summary
This decision matrix summarizes some of the key considerations and how they're address by each language in order to help you decide on the best programming language to use in your own projects. 

![Programming language](https://github.com/haianhgcs/KnowledgeCollection/blob/master/Wiki/images/Fun19.PNG)

* Scala and Java have complete API support with the ApacheSpark. So in case you want, for example, to use a craft processing engine for draft x, there is no way of using it in our Python. 

* In contrast to R and Python, Scala and Java are more complex to learn. As you have seen Java is a very language and in my opinion you should only it if there's no other choice. Python and R on the other hand are very easy to use and interpret. This is specially cruel for python but R can also be learned in a very short time frame 

* Java and Scala usually perform better than R and Python. Scala is one of the fastest languages and is only surpassed by C and C++. When it comes to third party libraries that support data signs that tries on the java virtual machine is still limited although catching up. 

* R and Python, in contrast, are very rich in libraries that support a data scientist. 

* And in Python, the famous pandas, NumPy, and SciPy libraries are commonly used among data scientists. But unfortunately, all those libraries are not parallelized. So unless you are using the ApacheSpark API you are only running on a single machine. 

The topic of programming language and data stores are already covered in the previous modules we are ready to explore Para-programming on Apache Spark. 

# 4. Functional Programming basics
Functional programming, or FP, makes use of the mathematical concept called "lambda calculus". To keep it very simple, it basically says that every computation can be expressed as an anonymous function which is applied to a data set. Lambda Calculus is too incomplete which basically means that you can convert any program into a pure function of program using Lambda Calculus.

## Functional Programming (FP)
* Mathematical concept of "Lambda Calculus"
* 1st implementation was LISP in the 50s
* Haskell is part of every computer science curriculum since the 90s
* Scala most recent representation
   - supports procedural and object oriented programming paradigms, so it is really flexible
* Python, R and Java also support some rudimentary FP principles. 

## Functions
![Programming language](https://github.com/haianhgcs/KnowledgeCollection/blob/master/Wiki/images/Fun20.PNG)

In procedural or object-oriented programming paradigms, you would have to iterate over the list and then increment each element. 

But in functional programming, the computation basically is sent to the data, and this makes it very easy to parallelize. So how does parallelization work on Apache Spark? Basically we just take the function and apply it to the data. But now, let's consider that a data set is so big that we have to distribute it on multiple notes. 

![Programming language](https://github.com/haianhgcs/KnowledgeCollection/blob/master/Wiki/images/Fun21.PNG)

## Parallelization
This can be done using HTFS the Hadoop distributed file system as mentioned in the previous lecture. And by using RDDs, your data automatically gets distributed among the main memory and disk storage of the cluster nodes in an Apache Spark cluster. 

![Programming language](https://github.com/haianhgcs/KnowledgeCollection/blob/master/Wiki/images/Fun22.PNG)

Now, we sent the function over the network to all Apache Spark worker nodes, and apply to subsets of the data on each of the worker nodes. The final result is the same as it would have applied the function on only a single node. 

![Programming language](https://github.com/haianhgcs/KnowledgeCollection/blob/master/Wiki/images/Fun23.PNG)

But note, this case our function was running three times in parallel without requiring changes to the function or code. 
So let's have a look how to do this using Python. 

Again, let's create a new Python notebook in the data science experience. 

![Programming language](https://github.com/haianhgcs/KnowledgeCollection/blob/master/Wiki/images/Fun24.PNG)

In order to send this function to the data, we can use the **map** function of the RDD. This function allows us to pass a function as parameter to it. The **lambda** literal in Python, creates an anonymous inner function in line. 
This way we define a function which takes a parameter x and then computes something with it. In this example, we increment the value by 1. There is no need to return the value because this expression will be evaluated by the Python compiler and returned. 

Let's have a look at the first 10 elements. 
We can see that every entry has been incremented by one as expected. Now, let's consider a slightly more advanced example. Imagine, you want to aggregate data from a list. In other words, you want to sum up all elements in that list. This is also known as Gaussian sum, with a closed form on n(n-1)/2. But let's implement it the naive way using Spark. 

So first, we create a list containing the integers from 1 to 100. Now we tell Spark to apply the reduce function which basically rolls up the list from left to right. Variable a, contains the intermediate sum, and variable b stands for a next element in the list, which basically just sums up everything. Until now, no computations were performed because Spark is using lazy evaluation, which means only computations needed are executed. By calling collect on the RDD, spark discovers that the computation of the reduced function actually is needed, and performs the computations. 
As you can see here, the result is 5050. 

### Summary
* Now you have seen how Spark capable of quickly working through big data, by lambda calculus distributing work between workers and parallelized computations. 
* All spark programs implemented this way are inherently parallel, so it doesn't matter if you analyze one kilobyte or one petabyte of data. Just add additional workers to Spark cluster and you're done. 