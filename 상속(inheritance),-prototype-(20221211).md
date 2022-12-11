### 상속이란?
- 객체의 로직을 그대로 물려 받거나 수정,변경해서 새로운 객체를 만들어 준다.
```
-    function Person(name){
        this.name = name;               // 프로프티를 셋팅하는 방법으로 생성자를 사용
        this.introduce = function(){
            return 'My name is '+this.name;
        }
    }
    var p1 = new Person('egoing');
    document.write(p1.introduce()+"<br/>");  // My name is egoing
---------------------------------
-    function Person(name){                      // 생성자(Person)
        this.name = name;
    }
    Person.prototype.name = null;                // 상속을 위한 준비작업, Person 객체에 prototype(프로프티)에
    Person.prototype.introduce = function(){     // name이라는 객체(프로프티)를 준것. 객체 introduce에 함수를 할당하면
            return 'My name is '+this.name;      // 그 객체 안에 메소드를 정의 할 수 있다.
    }
    var p1 = new Person('egoing');
    document.write(p1.introduce()+"<br/>");    // My name is egoing
```
### 상속의 사용방법
```
-    function Person(name){                 // 
        this.name = name;
    }
    Person.prototype.name = null;
    Person.prototype.introduce = function(){
            return 'My name is '+this.name;
    }
    function Programmer(name){               // 새로운 생성자(Programmer) 객체를 만들어서 Person 이라는 생성자를 만든 객체가
        this.name = name;                    // 동일한 기능을 갖도록 코드를 만든다.
    }                                         // Programmer 가 Person 을 상속한다.
    Programmer.prototype = new Person();
                                            // p1은 prototype의 생성자의 프로프티에 들어 있는 객체와 같다, new Person
    var p1 = new Person('egoing');          // 즉, 위에 있는 Person으로 만든 객체 이므로 객체가 갖고 있는 introduce의 메소드를 갖고있다.
    document.write(p1.introduce()+"<br/>");  // 그래서 p1.introduce를 출력하면 My name is egoing 출력된다.
                 // 'My name is egoing'
```
### 기능의 추가
```
-1) function Person(name){
        this.name = name;
    }
    Person.prototype.name = null;
    Person.prototype.introduce = function(){
            return 'My name is '+this.name;
    }
    function Programmer(name){
        this.name = name;
    }
    Programmer.prototype = new Person();       // 상속의 핵심적인 부분 .prototype 이다.
    Programmer.prototype.coding = function(){  // (추가 된 부분) 
        return "hello world";                  // Person(부모)은 introduce 메소드 만 있고,
    }                                          // Program(객체)은 상속된 introduce와 자기 만의 coding 두 가지 메소드가 있다.
    var p1 = new Programmer('egoing');
    document.write(p1.introduce()+"<br/>");
    document.write(p1.coding()+"<br/>");
                          //'My name is egoing'
                            'hello world'
------------------------------------------------------
-2) Person.prototype.name = null;
    Person.prototype.introduce = function(){
            return 'My name is '+this.name;
    }
    function Programmer(name){
        this.name = name;
    }
    Programmer.prototype = new Person();
    Programmer.prototype.coding = function(){
        return "hello world";
    }
    function Designer(name){
        this.name = name;
    }
    Designer.prototype = new Person();            // Person 이라는 공통의 부모가 있고
    Designer.prototype.design = function(){       // Programmer, Designer 객체가 Person이라는 객체를 상속하고 있다
        return "beautiful!";                     
    }                                             // Person은 기본적인 introduce를 가지고 있고
    var p1 = new Programmer('egoing');            // Programmer, Desinger는 상속 받은 introduce와
    document.write(p1.introduce()+"<br/>");       // 각자가 가지고 있는 coding과 design 메소드를 구현해서
    document.write(p1.coding()+"<br/>");          // 본래의 객체를 확장해서 자신에게 맞는 기능을 추가해서 확장한다.

    var p2 = new Designer('leezche');
    document.write(p2.introduce()+"<br/>");
    document.write(p2.design()+"<br/>");
         // My name is egoing
            hello world
            My name is leezche
            beautiful!
-----------------------------------------
-3)   function Person(name){
        this.name = name;
    }
    Person.prototype.name = null;
    Person.prototype.introduce = function(){
            return 'My nickname is '+this.name;  // name을 nickname으로 바꾸면
    }
    function Programmer(name){
        this.name = name;
    }
    Programmer.prototype = new Person();
    Programmer.prototype.coding = function(){
        return "hello world";
    }
    function Designer(name){
        this.name = name;
    }
    Designer.prototype = new Person();
    Designer.prototype.design = function(){
        return "beautiful!";
    }
    var p1 = new Programmer('egoing');
    document.write(p1.introduce()+"<br/>");
    document.write(p1.coding()+"<br/>");

    var p2 = new Designer('leezche');
    document.write(p2.introduce()+"<br/>");
    document.write(p2.design()+"<br/>");
        // My nickname is egoing             // 한번에 수정이 가능하다.
           hello world
           My nickname is leezche
           beautiful!
```
### prototype & prototype chain
```
-    function Ultra(){}
        Ultra.prototype.ultraProp = true;
    function Super(){}                        // 생성자(함수)
        Super.prototype = new Ultra();
    function Sub(){}
        Sub.prototype =new Super();       // Ultra(ultraProp=true)  ->  Super  ->  Sub   그래서 true 출력된다.: prototype의 chain
    var o = new Sub();                    // o 변수 안에는 생성자 Sub 는 true 를 출력 한다.
    console.log(o.ultraProp);      // 'true'
---------------------------------------
- function Ultra(){}
    Ultra.prototype.ultraProp = true;
    function Super(){}
    Super.prototype = new Ultra();
    function Sub(){}
    Sub.prototype = new Super();
    var o = new Sub();
    o.ultraProp = 1
    console.log(o.ultraProp);      // '1'
