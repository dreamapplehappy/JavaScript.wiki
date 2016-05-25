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

console.log(count);
console.log(result);
   ```