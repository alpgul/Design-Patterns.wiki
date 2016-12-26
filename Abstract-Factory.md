![](http://www.dofactory.com/images/diagrams/net/abstract.gif)
####**AbstractFactory **
ConcreteFactory tipinin şablonu. Soyut fabrika. 
####**ConcreteFactory ** 
Asıl Fabrika 
####**AbstractProduct  ** 
Product tipinin şablonu. Soyut ürün. 
####**Product **
Asıl Ürün 
####**Client  ** 
İstemci uygulamanın ulaştığı ara katman. Soyut Fabrika nesnesi üzerinden ürün üretir. Nesnenin üretiminden AbstractFactory arayüzünü uygulayan ConcreteFactory tipi sorumludur.
```java
// Abstract Factory 
public abstract class AbstractFactory     { 
public abstract AbstractProductA CreateProductA(); 
public abstract AbstractProductB CreateProductB();     
}
public class ConcreteFactory1 extend AbstractFactory{
public AbstractProductA CreateProductA(){
return new ProductA1();
}
public AbstractProductB CreateProductB(){
return new ProductB1();
}
}
public class ConcreteFactory2 extend AbstractFactory{
public AbstractProductA CreateProductA(){
return new ProductA2();
}
public AbstractProductB CreateProductB(){
return new ProductB2();
}
}
public abstract class AbstractProductA{
}
public abstract class AbstractProductB{
}
public class ProductA1 extend AbstractProductA{
}
public class ProductA2 extend AbstractProductA{
}
public class ProductB1 extend AbstractProductB{
}
public class ProductB2 extend AbstractProductB{
}
public class client{
private AbstractProductB _abstractProductB;
private AbstractProductA _abstractProductA;
private AbstractFactory _factory;
public Client(AbstractFactory factory)         
{
_abstractProductB = factory.CreateProductB();
_abstractProductA = factory.CreateProductA();         
}
}
public class app{
 public static void main(String[] args){
ProductClientA pcA = new client(new ConcreteFactory1());
ProductClientB pcB = new client(new ConcreteFactory2());
}
}
```