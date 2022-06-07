# Graphs
From [this](https://www.geeksforgeeks.org/graph-data-structure-and-algorithms/) article,

> A Graph is a non-linear data structure consisting of nodes and edges. The nodes are sometimes also referred to as vertices and the edges are lines or arcs that connect any two nodes in the graph. More formally a Graph can be defined as,

![sample-graph](https://www.geeksforgeeks.org/wp-content/uploads/undirectedgraph.png)

*PS: The edges are also called* **relationships**.

I **recommend** you read that full blog to know more about graphs.

## Types of graphs

There are 2 types of graphs:-
- SimpleGraph: Does not have explicit relation
- RelationalGraph: Has explicit relations.

#### SimpleGraph
In simplegaph, we need to pass the number of vertex our graph will have. In this example, There are only 4 vertex i.e  A,B,C & X
```java
SimpleGraph<String> graph = new SimpleGraph<>(4);  // number of vertex
graph.addEdge("A", "B");  
graph.addEdge("B", "C");  
graph.addEdge("C", "A");  
graph.addVertex("X");
```
This will form a graph like this,

![image](https://user-images.githubusercontent.com/65817230/172332969-6382504a-1cb7-42cb-9bb9-9c5ff447815a.png)

However, **you cannot save this graph in the database.** Database only allows graphs in which data implements the `Savable` interface. So you have to make a POJO which implements `Savable` in order to save it in the database.


#### RelationalGrpah
**Note:** You cannot directly store `primitive`s or `String`. You can only store `Savable` objects in this graph

```java
RelationalGraph<Person> graph = new RelationalGraph<>();  
Person bob = new Person("Bob",15);
Person john = new Person("John",17);
Person alice = new Person("Alice",12);  
Person steve = new Person("Steve",38); 
Person jorg = new Person("Jorg",40);

graph.addEdge(bob,john, "friend");  
graph.addEdge(john,bob, "friend"); // because both are friends  
graph.addEdge(bob,alice, "friend");  
graph.addEdge(alice,bob, "friend");  
graph.addEdge(steve,jorg, "friend");  
graph.addEdge(jorg,steve, "friend"); 

graph.addEdge(john,alice, "brother");  
graph.addEdge(alice,john, "brother"); // siblings are bi-directional   

graph.addEdge(jorg,steve, "son");  
graph.addEdge(steve,jorg, "father");  
graph.addEdge(bob,jorg, "son");  
graph.addEdge(jorg,bob, "father");
```
This will create a graph like this,

![image](https://user-images.githubusercontent.com/65817230/172332980-4c67a30e-3a38-414d-b63b-ff0a91651549.png)

You can see the `Person` class code [here](https://github.com/ErrorxCode/ClorographDB/blob/main/example/Person.java)

## Traversing a graph / iterating
We have already learnt to create graphs, it's now time to travel through them. Fortunately, you don't manually have to wright a algorithm to do so. It had been already done by us. You have to use the conventional method.
For example,

*Tip: You can **cast every object in the array** to the type of data stored i.e `Person` in this case.*

#### To search for a person with age < 20
```java
Object[] results = graph.search(person -> person.age < 20);  
for (Object user : results)  
    System.out.println(user);
```

#### To search for a person with name 'Alice`
```java
Object[] results = graph.search(person -> person.name.equal("Alice"));  
System.out.println(results[0])
```

#### To get adjacent nodes of a node
```java
List<Person> neighbours = graph.getAdjacentVertices(new Person("Alice",12));  
// or  
List<Person> neighbours = graph.getAdjacentVertices(graph.getDataById("Alice"));
```
The `graph.getDataById("Alice")` will return the same `Person` object that is flying in the graph somewhere. **Here,** "Alice" is the id of the `Person` returned by [getId()](https://github.com/ErrorxCode/ClorographDB/blob/main/example/Person.java#L40) method of `Savable` class.


#### Some more method's
- `boolean hasEdge = graph.hasEdge(alice,bob)`  check if relation exists between two nodes.  
- `boolean exist = graph.hasVertex(steve);` check if graph containt the person
- `Person bob = graph.getDataById("Bob")` to get the data object form it's id.

Every method of the `Graph` take the data object as the argument. But you might not always have the data, especially when you opened the graph from the database. So you can *get the data by its id* using this method and then can pass this in the methods.


## That's all
That's all about the graph. Now you have mastered the graph data structure, Now if you don't have completed DSA yet, go for it. It will help you to create the best graph.