
Java Architecture and Garbage Collectors:

JDK contains JRE and JVM

https://www.geeksforgeeks.org/jvm-works-jvm-architecture/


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

https://medium.com/@kasunpdh/garbage-collection-how-its-done-d48135c7fe77

https://www.geeksforgeeks.org/types-of-jvm-garbage-collectors-in-java-with-implementation-details/


**How can u call garbage collections:**

     System.gc();
     Runtime.getRuntime().gc();

**Searching:**

**Linear Search:**
time complexity o(n)
space complexity o(1)

```

public static int linearSearch(int arr[], int elementToSearch) {

    for (int index = 0; index < arr.length; index++) {
        if (arr[index] == elementToSearch)
            return index;
    }
    return -1;
}

```

Linear Search can be used for searching in a small and unsorted set of data which is guaranteed not to increase in size by much.

It is a very basic search algorithm but due to its linear increase in time complexity, it does not find application in many production systems.

**Binary search:**

time complexity o(logn)
space complexity o(1)

```

public static int binarySearch(int arr[], int elementToSearch) {

    int firstIndex = 0;
    int lastIndex = arr.length - 1;

    // termination condition (element isn't present)
    while(firstIndex <= lastIndex) {
        int middleIndex = (firstIndex + lastIndex) / 2;
        // if the middle element is our goal element, return its index
        if (arr[middleIndex] == elementToSearch) {
            return middleIndex;
        }

        // if the middle element is smaller
        // point our index to the middle+1, taking the first half out of consideration
        else if (arr[middleIndex] < elementToSearch)
            firstIndex = middleIndex + 1;

        // if the middle element is bigger
        // point our index to the middle-1, taking the second half out of consideration
        else if (arr[middleIndex] > elementToSearch)
            lastIndex = middleIndex - 1;

    }
    return -1;
}

```

It is the most commonly used search algorithm in most of the libraries for searching. The Binary Search tree is used by many data structures as well which store sorted data.

Binary Search is also implemented in Java APIs in the Arrays.binarySearch method.



