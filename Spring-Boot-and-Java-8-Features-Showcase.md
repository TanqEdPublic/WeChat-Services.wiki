# Useful techniques from Spring Boot and Java 8

## Spring Boot CommandLineRunner interface and Java 8 lambda

```java
@Bean
public CommandLineRunner runner(MyClass myClass){
   return args -> {
      //Run some process here
   };
} 
```