### argument
- 변수에 담긴 숨겨진 유사 배열, 이 배열에는 함수를 호출할 때 입력한 인자가 담겨있다.
```
   function sum(){                              // sum은 매개변수(parameter)가 현재 없다
        var i, _sum = 0;
        for(i = 0; i<arguments.length; i++){    // arguments.length는 4개(1,2,3,4)
            document.write(i+':'+arguments[i]+'<br/>');
            _sum += arguments[i];
        }
        return _sum;
      
    }
    document.write('result:' + sum(1,2,3,4));

// 0:1
   1:2
   2:3
   3:4
   result:10
```
### 매개변수의 수
```
- function zero(){
       console.log(
        'zero.length', zero.length,
        'arguments', arguments.length
       );
    }
    zero();      // zero.length 0 arguments 0

- function one(arg1){                     // 매개변수는 1개
       console.log(
        'one.length', one.length,       // 1
        'arguments', arguments.length    // 2
       );
    }
    one('val1','val2');  // one.length 1 arguments 2  // 인자는 2개
```
### 함수의 호출
```
- function sum(arg1, arg2){
       return arg1+arg2;
    }
    alert(sum(1,2));     // 3    

- function sum(arg1, arg2){
       return arg1+arg2;
    }
    alert(sum.apply(null,[1,2]));    // 3  // 복잡해서 쓰지 않음














  

