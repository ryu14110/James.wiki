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
