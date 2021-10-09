
Java Architecture and Garbage Collectors:

JDK contains JRE and JVM


**Types:**

Reference count 
Mark and sweep 
Mark, sweep and compact
Mark and copy 
generation GC

**Algorithm:**

**Serial GC:**
single threaded and small heap size

**parallel GC:**
multiple threads
default for java8

**concurrent mark and sweep:**
application pause is only with marking and sweeping 

**G1 GC: **
large heap size, it divides the heap memory into smaller size and do the mark and sweep.
default for java9

**Z GC:**
no pause and does it in less than 10ms. handles large heap size from 10MB to 16TB
used in java11 and more.


https://www.baeldung.com/java-classnotfoundexception-and-noclassdeffounderror

https://www.geeksforgeeks.org/jvm-works-jvm-architecture/

https://medium.com/@kasunpdh/garbage-collection-how-its-done-d48135c7fe77

https://www.geeksforgeeks.org/types-of-jvm-garbage-collectors-in-java-with-implementation-details/


**How can u call garbage collections:**

     System.gc();
     Runtime.getRuntime().gc();



