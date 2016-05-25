# 基本知识
1. JavaScript的值有两种，分别是`基本类型值`和`引用类型值`；其中`基本类型值`分为`Undefined`，`Null`，`Boolean`，`Number`，`String`。
2. JavaScript中的函数的参数是按值传递的，不管传递的参数是`基本类型`，还是`引用类型`。举个例子：
   ```javascript
   var count = 10;

function add(num){
  num += 10;
  return num;
}

var result = add(count);

console.log(count); // 10
console.log(result); // 20
 
// 关于对象的传递实际上传递的是对象在内存中的地址
var person = new Object();

function setName(obj) {
  obj.name = 'dreamapple';
  obj = new Object(); // 此时obj的值更换成了新的内存地址
  obj.name = 'happy';
}

setName(person);

console.log(person.name);
   ```
具体可以看这个[demo][1]

[1]: http://pythontutor.com/visualize.html#code=var+person+%3D+new+Object(%29%3B%0A%0Afunction+setName(obj%29+%7B%0A++obj.name+%3D+'dreamapple'%3B%0A++obj+%3D+new+Object(%29%3B+//+%E6%AD%A4%E6%97%B6obj%E7%9A%84%E5%80%BC%E6%9B%B4%E6%8D%A2%E6%88%90%E4%BA%86%E6%96%B0%E7%9A%84%E5%86%85%E5%AD%98%E5%9C%B0%E5%9D%80%0A++obj.name+%3D+'happy'%3B%0A%7D%0A%0AsetName(person%29%3B%0A%0Aconsole.log(person.name%29%3B%0A&mode=display&origin=opt-frontend.js&cumulative=false&heapPrimitives=false&textReferences=false&py=js&rawInputLstJSON=%5B%5D&curInstr=4