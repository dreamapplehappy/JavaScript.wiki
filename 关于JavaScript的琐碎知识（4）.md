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
3. JavaScript中可以使用`typeof`来检测基本数据类型，使用`typeof`来检测引用类型的值。但是需要注意的是，使用`typeof null`返回的是`object`。具体可以看这个[demo][2]
4. asd
   
[2]:http://pythontutor.com/visualize.html#code=//+%E5%9F%BA%E6%9C%AC%E6%95%B0%E6%8D%AE%E7%B1%BB%E5%9E%8B%0Avar+a+%3D+undefined%3B%0Avar+b+%3D+null%3B%0Avar+c+%3D+true%3B%0Avar+d+%3D+20%3B%0Avar+e+%3D+'dreamapple'%3B%0A%0Aconsole.log(typeof+a,+typeof+b,+typeof+c,+typeof+d,+typeof+e%29%3B%0A%0A//+%E5%BC%95%E7%94%A8%E7%B1%BB%E5%9E%8B%E7%B1%BB%E5%9E%8B%0Avar+f+%3D+/d/%3B%0Avar+g+%3D+%5B1,2%5D%3B%0Avar+h+%3D+%7B%7D%3B%0Avar+i+%3D+function(%29%7B+return+true%3B%7D%3B%0A%0Aconsole.log(f+instanceof+RegExp,+%0Ag+instanceof+Array,+h+instanceof+Object,%0Ai+instanceof+Function%0A%29%3B+//+true+true+true+true%0A&mode=display&origin=opt-frontend.js&cumulative=false&heapPrimitives=false&textReferences=false&py=js&rawInputLstJSON=%5B%5D&curInstr=11
[1]: http://pythontutor.com/visualize.html#code=var+person+%3D+new+Object(%29%3B%0A%0Afunction+setName(obj%29+%7B%0A++obj.name+%3D+'dreamapple'%3B%0A++obj+%3D+new+Object(%29%3B+//+%E6%AD%A4%E6%97%B6obj%E7%9A%84%E5%80%BC%E6%9B%B4%E6%8D%A2%E6%88%90%E4%BA%86%E6%96%B0%E7%9A%84%E5%86%85%E5%AD%98%E5%9C%B0%E5%9D%80%0A++obj.name+%3D+'happy'%3B%0A%7D%0A%0AsetName(person%29%3B%0A%0Aconsole.log(person.name%29%3B%0A&mode=display&origin=opt-frontend.js&cumulative=false&heapPrimitives=false&textReferences=false&py=js&rawInputLstJSON=%5B%5D&curInstr=4