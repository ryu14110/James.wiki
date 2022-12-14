### 반복문 : while , for
* while 문
```
- while (조건) {
   반복해서 실행할 코드
  }

- while(true){
      document.write("Coding everybody <br/>")_;
  }                                                 // 무한 loop 반복문(끝이 없이 반복)

  var i = 0;                                       // 0 부터, (초기화)
- while(i<10){                                     // 10 될 때까지, (반복 조건)
      document.write("Coding everybody" +i+ "<br/>")_;   // Coding everybody 0 ~ 9
      i=i+1;                                       // 0+1=1, (반복 실행)
  }   
````
* for 문 (while 문 보다 간단하다)
```
- for(var i=0; i<10; i=i+1){                            // (초기화,반복 조건, 반복 실행) 한 곳에 다 들어감
      document.write("Coding everybody" +i+ "<br/>")_;   // Coding everybody 0 ~ 9, 
  }                                                      // i=i+1 과 i++와 ++i 같다,
```
* 반복문 없다면 ??
```
- for(var i=0; i<1000; i=i+1){                                 // 1000번을 반복 한다면
      document.write("Coding everybody" +i+ "<br/>")_;   // Coding everybody 0 ~ 1000, 
  }                                                       //  +(i+1)+ : 1~999,  +(i*2)+ : 2의 배수
```
* 반복문의 제어
```
- for(var i=0; i<10; i++){   
      if(i===5){                                    // i 값이 5가 되었을 때 break 되고 빠져 나감
         break;                            
      document.write("Coding everybody" +i+ "<br/>")_;   // Coding everybody 0 ~ 4, 
  }                                                    
- for(var i=0; i<10; i++){   
      if(i===5){                             // 5 가 빠지고 계속 됨 (continue 그 순간에만 종료 후 계속 된다.)
         continue;                            
      document.write("Coding everybody" +i+ "<br/>")_;   // Coding everybody 0,1,2,3,4,6,7,8,9 
  }    
```
* 반복문의 중첩(반복문 안에 반복문이 들어감)
```
- for(var i=0; i<10; i++){   
      for(var j=0; j<10; j++){                            
         document.write("Coding everybody" +i+j+ "<br/>")_;   // Coding everybody 00, ~99 
  }    
```

                                        