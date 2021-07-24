RDD 

<pre>
RDD known as Resilient Distributed Dataset in Spark is an Immutable (not susceptible to change / 
unchanging) distributed huge collection of object sets.
Each RDD is split into multiple partitions (smaller units), which may be computed on different 
aspects of nodes of the cluster. 
</pre>
 
<pre><em>RDD can be created in following distinct ways:
1.) By loading an external dataset (eg, calling sc.textFile(" ") method)
2.) By distributing a set of collection of objects (eg. a list or set) in the driver program 
    created. (eg. invoking parallelize method in the driver program)
3.) By applying Transformation operations on existing RDDs.
</pre>