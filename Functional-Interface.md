Summary

1. Contains Exactly one Abstract method (SAM : Single abstract method)
2. Can contain any number of default or static methods
3. Acts as Type for Lambda Expression
```java
Runnable r=()->{
		for(inti=0;i<10;i++){
		     System.out.println("Childthread");
		}
		};
```
		
4. Can be used for invoking Lambda Expression
	r.run(), i.m1();

If an interface contain exactly one abstract method, such type of interfaces are called functional interfaces and the method is called functional method or single abstract method (SAM). 

Ex: 
1) Runnable  It contains only run() method 
2) Comparable  It contains only compareTo() method 
3) ActionListener  It contains only actionPerformed() 
4) Callable  It contains only call() method 

Inside functional interface in addition to single Abstract method (SAM) we can write any number of default and static methods 

Java 8  introduced @Functional Interface annotation 

	• to specify that the interface is Functional Interface. 
	• compiler gives an error message If we are not declaring that abstract method
