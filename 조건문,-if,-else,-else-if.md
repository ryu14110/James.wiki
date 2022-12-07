# (조건문)
'''javascript
if(true){
   alert('result:true');       // result : true
 }
'''
if(false){
   alert('result:true');       // 출력하지 않음
 }

if (true){
  alert(1);   // 1
  alert(2);   // 2
  alert(3);   // 3
  alert(4);   // 4
  }
  alert(5);   // 5

if (false){
  alert(1);   
  alert(2);   
  alert(3);   
  alert(4);   
  }
  alert(5);   // 5


(if ~ else)

if (true){
  alert(1); 
 } else {
  alert(2);
 }              // 1

if (false){
  alert(1); 
 } else {
  alert(2);
 }              // 2
'''

# (else ~ if)
'''
if (false){
  alert(1); 
 } else if(true) {
  alert(2);
 } else if(true) {
  alert(3);
 } else {
  alert(4);
 }              // 2

if (false){
  alert(1); 
 } else if(false) {
  alert(2);
 } else if(true) {
  alert(3);
 } else {
  alert(4);
 }              // 3

if (false){
  alert(1); 
 } else if(false) {
  alert(2);
 } else if(false) {
  alert(3);
 } else {
  alert(4);
 }              // 4
'''