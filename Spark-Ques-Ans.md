## What is the SMALL FILE PROBLEM in Big Data? How Delta Lake provides a more optimal solution?

Data is often written in very small files and directories. This data may be spread across a datacenter or even across the world (ie not co-located ). The result is that a query on this data may be very slow due to : 

1. Network Latency
2. Volume of file's metadata

The solution is to compact many small files into one larger file. Delta Lake has a mechanism for compacting small files:

* Delta Lake supports the Optimize operation,which performs file compaction.
* Small









