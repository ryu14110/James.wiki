### 상속이란?
- 객체의 로직을 그대로 물려 받거나 수정,변경해서 새로운 객체를 만들어 준다.
```
-    function Person(name){
        this.name = name;
        this.introduce = function(){
            return 'My name is '+this.name;
        }
    }
    var p1 = new Person('egoing');
    document.write(p1.introduce()+"<br/>");  // My name is egoing