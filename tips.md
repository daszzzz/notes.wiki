# Tips

## Array

### 給函数传递空参数

`method(...['parameter1', , 'parameter3'])`

### 复制

``` javascript

  document.querySelector('#input').select();
  document.execCommand('copy');

```

> [document.execCommand](https://developer.mozilla.org/zh-CN/docs/Web/API/Document/execCommand#%E5%91%BD%E4%BB%A4)

### 数组循环

> [Create an easy loop using an array](http://www.jstips.co/en/javascript/make-easy-loop-on-array)

### 数组扁平化

```javascript
  [].concat.apply([], myArray)
  myArray.reduce((r, i) => r.concat(i))
  [].concat(...myArray)
```

### 开头末尾插入元素且不改变原数组

```javascript
  var arr = [1,2,3];
  arr.concat(42);
  [42].concat(arr);
```

### 可以同时接受多个参数或者单个数组为参数的函数

```javascript
  const func = (...args) => {
    const params = [].concat(...args) // 利用 concat 能同时接受多个参数或单个数组的特性
    console.log(params)
  }
```

### 类数组转化为数组

```javascript

  // nodeList 或者 arguments 是类数组
  Array.from(nodeList);
  [...nodeList];
  Array.apply(null, nodelist);
  Array.prototype.slice.call(nodelist);

```

### 数组求最大值

```javascript

  Math.max.apply(null, arr)
  Math.max(...arr)

```

### 数组置空

```javascript

  let arr = [1, 2, 3]
  arr.length = 0 // 影响所有 arr 引用
  arr = [] // 不影响 arr 引用

```

### 数组去重

```javascript

  array.reduce((r, item) => ((!r.includes(item) && r.push(item)), r), [])
  array.filter((item, index, array) => array.indexOf(item) === index)
  [...new Set(array)]

```

### 创建一个 1 到 N 的数组

```javascript

  Array.apply(null, {length: N}).map(Function.call, Number);
  Array.from(new Array(N), (val,index) => index);

```

## Function

### 操作事件

```javascript

  function handleEvent (eventName, {onElement, withCallback, useCapture = false} = {}, thisArg) {
    const element = onElement || document.documentElement

    function handler (event) {
      if (typeof withCallback === 'function') {
        withCallback.call(thisArg, event)
      }
    }

    handler.destroy = function () {
      return element.removeEventListener(eventName, handler, useCapture)
    }

    element.addEventListener(eventName, handler, useCapture)
    return handler
  }

  // Anytime you need
  const handleClick = handleEvent('click', {
    onElement: element,
    withCallback: (event) => {
      console.log('Tada!')
    }
  })

  // And anytime you want to remove it
  handleClick.destroy()
```

### 可选参数

```javascript

  function example(err, ...args) {
    const callback = (typeof args[args.length-1] === 'function') ? args.pop() : null;
    const [optionalA = null, optionalB = null] = args;

    if (err && callback) return callback(err);

    /* do your thing */
  }

```

### 随机打乱一个数组

```javascript

  const shuffle = ([...arr]) => {
    let m = arr.length;
    while(m) {
      const n = Math.floor(Math.random() * m--);
      [arr[n], arr[m]] = [arr[m], arr[n]];
    }
    return arr;
  };

```

### 快速排序

```javascript

  const bubbleSort = ([...arr]) => {
    const swapper = (i ,j) => [arr[i], arr[j]] = [arr[j], arr[i]]
    for(let i = 0; i < arr.length; i++) {
      for(let j = i + 1; j < arr.length; j++) {
        if(arr[i] > arr[j]) swapper(i, j)
      }
    }
    return arr
  }

```

### 冒泡排序

```javascript

  const bubbleSort = ([...arr]) => {
    const swapper = (i ,j) => [arr[i], arr[j]] = [arr[j], arr[i]]
    for(let i = 0; i < arr.length; i++) {
      for(let j = i + 1; j < arr.length; j++) {
        if(arr[i] > arr[j]) swapper(i, j)
      }
    }
    return arr
  }

```

### 子字符串

```javascript

  const isContain = (a, b) => {
    const [aList, bList] = [a, b].map(arr => arr.split(''))
    for(let i = 0; i < bList.length; i++) {
      for(let j = 0; j < aList.length; j++) {
        if(bList[i + j] !== aList[j]) break
        if(j === aList.length) return i
      }
    }
    return -1
  }

```

### 默认参数

```javascript
  const mandatory = messafhf => {
    throw new Error(parameter ? `Missing parameter ${parameter}` : 'Missing parameter')
  }

  const getSum = (a = _err('a is not defined'), b = _err('b is not defined')) => a + b
```

### 使用闭包或 bind 传参回调函数

```javascript

  function callback(a, b) {
    return function() {
      console.log('sum = ', (a+b));
    }
  }

  var x = 1, y = 2;
  document.getElementById('someelem').addEventListener('click', callback(x, y));

  var alertText = function(text) {
    alert(text);
  };

  document.getElementById('someelem').addEventListener('click', alertText.bind(this, 'hello'));

```


## String

### 字符串按顺序排列

``` javascript
  ['Shanghai', 'New York', 'Mumbai', 'Buenos Aires'].sort((a,b) => a.localeCompare(b))
```

### indexOf

```javascript
  var someText = 'text';
  ~someText.indexOf('asd');
  someText.includes('txet');
```

## Object

### 检查一个属性是否在对象中

``` javascript
  var myObj = {
    name: '@tips_js'
  };

  myObj.hasOwnProperty('name'); // true
  'name' in myObj; // true

  myObj.hasOwnProperty('valueOf'); // false, 不检查原型链
  'valueOf' in myObj; // true， 检查原型链
```

## Other

### 嵌套条件

```javascript
  // 使用 object 判断
  var colorObj = {
    'black': printBlackBackground,
    'red': printRedBackground,
    'blue': printBlueBackground,
    'green': printGreenBackground,
    'yellow': printYellowBackground
  };

  if (color in colorObj) {
    colorObj[color]();
  }
```