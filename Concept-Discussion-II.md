**Class can be made immutable:**

* Make your class final, so that no other classes can extend it.

* Make all your fields final, so that they’re initialised only once inside the constructor and never modified afterward.
* Don’t expose setter methods.
* When exposing methods which modify the state of the class, you must always return a new instance of the class.
* If the class holds a mutable object:
    * Inside the constructor, make sure to use a clone copy of the passed argument and never set your mutable field to the real instance passed through constructor, this is to prevent the clients who pass the object from modifying it afterwards.
    * Make sure to always return a clone copy of the field and never return the real object instance.

**Fail Fast and Fail safe:**

https://www.educative.io/edpresso/fail-fast-vs-fail-safe-iterators-in-java?aid=5082902844932096&utm_source=google&utm_medium=cpc&utm_campaign=edpresso-dynamic&utm_term=&utm_campaign=Dynamic+-+Edpresso&utm_source=adwords&utm_medium=ppc&hsa_acc=5451446008&hsa_cam=8092184362&hsa_grp=86276435689&hsa_ad=397226000870&hsa_src=g&hsa_tgt=dsa-837376625453&hsa_kw=&hsa_mt=b&hsa_net=adwords&hsa_ver=3&gclid=Cj0KCQjwwY-LBhD6ARIsACvT72M4g64SADPPSXdpG13FGiFC8Lir9hkAi3Wrj9vq4_tfWTMx86R4txYaAsNUEALw_wcB


Different blocks and their order of execution in Java Class

Static Block
Init Block(Anonymous Block)
Constructor


```

public class test1 {

    {
        System.out.println("parent Inside Ananymous Block");
    }

    static {
        System.out.println("parent Inside Static Block");
    }

    test1() {
        System.out.println("parent Inside Constructor of Class");
    }
}

public class test extends test1{

    {
        System.out.println("child Inside Ananymous Block");
    }

    /*
     * Now Creating the Static Block in Class
     */
    static {
        System.out.println("child Inside Static Block");
    }

    /*
     * Here Creating the Constructor of Class
     */
    test() {
        System.out.println("child Inside Constructor of Class");
    }

    public static void main(String[] args) {
test obj = new test();


    }
}

```

output:

```
parent Inside Static Block
child Inside Static Block
parent Inside Ananymous Block
parent Inside Constructor of Class
child Inside Ananymous Block
child Inside Constructor of Class
```

Comparable and Comparator both are interface:

class should implement comparable and override comapreTo -> this takes single parameter and compare with "this"
class should implement Comparator and override compare -> takes two parameter

priority Queue:

use poll or peek to see the data in sorted form. if you use object, use the comparator

```
public static void main(String[] args) {

    PriorityQueue<Integer> ob = new PriorityQueue<>(10, Integer::compareTo);

    ob.add(8);
    ob.add(5);
    ob.add(3);

    while (ob.iterator().hasNext()) {
      System.out.print(ob.poll());
    }
  }

```

