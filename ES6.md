一、let const var区别

1.变量提升：

var存在，声明会提升到作用域顶部，值为 undefined

```
console.log(num); // undefined
var num = 10;
```

let同const不存在，声明前使用会报错（暂时性死区）

```
console.log(num); // 报错：Cannot access 'num' before initialization
let num = 10;
```

2.重复声明：

var允许重复声明，后声明的会覆盖前声明的

```
var num = 10;
var num = 20;
console.log(num); // 20
```

let同const不允许重复声明，重复声明会报语法错误

```
let num = 10;
let num = 20; // 报错：Identifier 'num' has already been declared
```

3.作用域：

var仅函数作用域和全局作用域，无块级作用域：

```
if (true) {
 var num = 10;
 }
 console.log(num); // 10（if块外可访问）
```

let同const块级作用域（代码块、if、while、for 等语句块内有效）：

```
if (true) {
 let num = 10;
 }
 console.log(num); // 报错：num is not defined（if块外不可访问）
```

4.初始值：

var同let 声明时可赋值也可不赋值：

```
var num;
num = 10;
console.log(num); // 10
```

const声明时必须赋初始值：

```
const PI; // 报错：Missing initializer in const declaration
const PI = 3.14; // 正确
```

5.值修改：

var同let 值可修改：

```
var num = 10;
num = 20;
console.log(num); // 20
```

const基本数据类型不可修改；引用数据类型（数组、对象）可修改内部元素 / 属性，但不能重新赋值指向新地址

```
引用数据类型 - 数组
const arr = [1, 2, 3];
arr.push(4); // 允许修改内部元素
console.log(arr); // [1,2,3,4]
arr = [4,5,6]; // 报错：Assignment to constant variable
```

6.全局变量挂载：

 var声明的全局变量会挂载到 window 对象上

```
var num = 10;
console.log(window.num); // 10
```

let同const声明的全局变量不会挂载到 window 对象上

```
let num = 10;
console.log(window.num); // undefined
```



二、箭头函数
1.声明方式 ：使用 “=>” 省略 function 关键字简化声明，如let fn = (a, b) => { return a + b; }。
2.特性 ：this 是静态的，始终指向声明时所在作用域下this的值，不受 call、apply 等改变；不能作为构造函数实例化对象；不能使用 arguments 变量。

```
const obj1 = { name: "obj1" };
const obj2 = { name: "obj2" };

const arrowFn = () => {
  console.log(this.name);
};

arrowFn.call(obj1); // 输出 undefined（this 仍指向全局，而非 obj1）
arrowFn.apply(obj2); // 同样输出 undefined
```

3.具体来说，判断箭头函数 `this` 的指向可以遵循以下步骤：

​		找到箭头函数**声明的位置**（即它被定义的代码块）；

​		该位置所在的**外层作用域**（可能是普通函数、对象方法、全局作用域等）的 `this` 指向，就是箭头函数的 `this` 指向；

​		若外层作用域还是箭头函数，则继续向外层查找，直到找到非箭头函数的作用域或全局作用域。

```
const arrowFn = () => {
  console.log(this); // 指向全局对象
};
arrowFn(); 

//普通函数内部的箭头函数
const obj = {
  name: "test",
  fn: function() {
    const arrowFn = () => {
      console.log(this.name); // 输出 "test"
    };
    arrowFn();
  }
};
obj.fn(); 
```

4.简写 ：当行参只有一个时可省略小括号；当代码体只有一条语句时可省略花括号和 return 语句。

```
// 单参数简写
const double = n => {
  return n * 2;
};
// 进一步简写
const doubleShort = n => n * 2;

// 无参数需保留小括号
const sayHi = () => console.log("Hello!");
```

5.应用场景 ：适合与 this 无关的回调，如定时器、数组方法回调；不适合与 this 有关的回调，如 DOM 元素事件回调、对象方法。

6.箭头函数和普通函数的区别

①改变普通函数 this 指向的方法有 call ()、apply ()、bind ()（通过方法强制绑定）、作为对象方法调用（动态绑定到对象）、用 new 关键字（指向新实例），箭头函数 this 无法改变。

②构造函数特性不同
普通函数：可作为构造函数，通过new实例化对象（this指向新创建的实例）。
箭头函数：不能作为构造函数，使用new调用会报错（因箭头函数没有prototype属性）。
③arguments 对象支持不同
普通函数：内部可通过arguments对象获取实参列表（类数组）。
箭头函数：不支持arguments对象，需通过rest参数（...args）获取实参。



三、promise

Promise概念与作用：异步编程新方案：ES6引入的Promise是异步编程新解决方案，主要解决回调地狱问题，避免层层回调嵌套。Promise是构造函数，可实例化对象，构造函数内部封装异步操作，能获取成功和失败结果。

1.Promise基本使用：

```
// 创建Promise实例，函数有resolve和reject两个形参，用于改变Promise对象状态，分别对应成功和失败
const promise = new Promise((resolve, reject) => {
  // 执行异步操作（如接口请求、文件读取）
  setTimeout(() => {
    const success = true;
    if (success) {
      // 成功时调用resolve，状态变为fulfilled
      resolve("操作成功的结果");
    } else {
      // 失败时调用reject，状态变为rejected
      reject("操作失败的原因");
    }
  }, 1000);
});
```

2.then方法的使用

```
     //创建 promise 对象
        const p = new Promise((resolve, reject)=>{
            setTimeout(()=>{
                resolve('用户数据');
                // reject('出错啦');
            }, 1000)
        });

        //调用 then 方法  then方法的返回结果是 Promise 对象, 对象状态由回调函数的执行结果决定
        //1. 如果回调函数中返回的结果是 非 promise 类型的属性, 状态为成功, 返回值为对象的成功的值
         const result = p.then(value => {
             console.log(value);
             //1. 非 promise 类型的属性
             // return 'iloveyou';
             //2. 是 promise 对象
             // return new Promise((resolve, reject)=>{
             //     // resolve('ok');
             //     reject('error');
             // });
             //3. 抛出错误
             // throw new Error('出错啦!');
             throw '出错啦!';
         }, reason=>{
             console.warn(reason);
         });
        //链式调用
        p.then(value=>{
        }).then(value=>{
        });
```

3.Promise读取文件读取

```
//1. 引入 fs 模块
const fs = require('fs');

//2. 调用方法读取文件
// fs.readFile('./resources/为学.md', (err, data)=>{
//     //如果失败, 则抛出错误
//     if(err) throw err;
//     //如果没有出错, 则输出内容
//     console.log(data.toString());
// });

//3. 使用 Promise 封装
const p = new Promise(function(resolve, reject){
    fs.readFile("./resources/为学.mda", (err, data)=>{
        //判断如果失败
        if(err) reject(err);
        //如果成功
        resolve(data);
    });
});

p.then(function(value){
    console.log(value.toString());
}, function(reason){
    console.log("读取失败!!");
});

```

4.Promise封装Ajax操作：

```
//创建XMLHttpRequest对象，进行初始化、发送请求、绑定事件处理响应结果，根据状态码判断成功或失败。
// 接口地址: url
        const p = new Promise((resolve, reject) => {
            //1. 创建对象
            const xhr = new XMLHttpRequest();

            //2. 初始化
            xhr.open("GET", "url");

            //3. 发送
            xhr.send();

            //4. 绑定事件, 处理响应结果
            xhr.onreadystatechange = function () {
                //判断
                if (xhr.readyState === 4) {
                    //判断响应状态码 200-299
                    if (xhr.status >= 200 && xhr.status < 300) {
                        //表示成功
                        resolve(xhr.response);
                    } else {
                        //如果失败
                        reject(xhr.status);
                    }
                }
            }
        })
        //then方法可链式调用，可在回调函数中嵌套异步任务，杜绝回调地狱现象。
        //指定回调
        p.then(function(value){
            console.log(value);
        }, function(reason){
            console.error(reason);
        });
```

5.catch方法介绍：

指定失败回调：catch方法用于指定Promise对象失败的回调，是一种语法糖，相当于then方法不指定第一个参数,没有catch方法，仅用then方法也能完成相关功能。

```
const p = new Promise((resolve, reject)=>{
            setTimeout(()=>{
                //设置 p 对象的状态为失败, 并设置失败的值
                reject("出错啦!");
            }, 1000)
        });

        // p.then(function(value){}, function(reason){
        //     console.error(reason);
        // });

        p.catch(function(reason){
            console.warn(reason);
        });
```



四、promise和ajax的区别及和async/await的区别

1.promise与ajax的区别

Promise：异步编程范式（用于管理异步操作的状态和结果）,解决异步操作的回调地狱问题，统一异步代码的处理逻辑,可用于封装 Ajax，使 Ajax 代码更易读、易维护

Ajax：异步请求技术（用于客户端与服务器通信）， 发起 HTTP 请求（如 GET/POST），获取服务器数据 ,本身是异步操作，可被 Promise 封装

```
//Promise封装Ajax 请求
function fetchData(url) {
  return new Promise((resolve, reject) => {
    const xhr = new XMLHttpRequest(); // Ajax 核心对象
    xhr.open('GET', url);
    xhr.onload = () => resolve(xhr.responseText);
    xhr.onerror = () => reject(xhr.statusText);
    xhr.send();
  });
}
```

2.promise与async/await的区别：

两者都是异步编程解决方案，async/await 是 Promise 的语法糖，基于 Promise 实现。核心区别在于写法和使用方式：

promise：基于链式调用（ `.then()` `.catch()` ），通过回调函数处理异步结果， 通过 `.catch()` 捕获错误，或在 `.then()` 的第二个参数中处理。独立的异步管理机制，不依赖其他语法。

```
//promise处理异步
function fetchData() {
  return ajaxPromise('url1')
    .then(data1 => {
      return ajaxPromise('url2?param=' + data1.id);
    })
    .then(data2 => {
      console.log(data2);
      return data2;
    })
    .catch(err => console.log('错误：', err));
}
```

async/await：基于同步语法风格，用 `await` 直接获取异步结果，代码结构更接近同步逻辑，通过 `try/catch` 捕获错误（更符合同步代码的错误处理习惯）。必须依赖 Promise：await 后面必须是 Promise 对象；async 函数的返回值会被自动包装为 Promise。

```
// async/await 处理同步
async function fetchData() {
  try {
    const data1 = await ajaxPromise('url1'); // 等待第一个请求完成
    const data2 = await ajaxPromise('url2?param=' + data1.id); // 等待第二个请求
    console.log(data2);
    return data2;
  } catch (err) {
    console.log('错误：', err); // 统一捕获所有 await 中的错误
  }
}
```



五、变量解构赋值

ES6 允许按照一定模式从数组和对象中提取值，直接对变量进行赋值。

1.数组解构赋值

变量顺序与数组元素位置一一对应，可跳过部分元素（如let [小刘, , 小赵] = F4仅取第 1 和第 3 个元素）。
实际开发中数组解构使用频率较低，但在处理返回值为数组的函数时较便捷。

```
// 定义数组
const F4 = ['小沈阳', '刘能', '赵四', '宋小宝'];

// 数组解构赋值（按位置匹配）
let [小刘, 老刘, 小赵, 小宋] = F4;

// 输出结果
console.log(小刘); // 小沈阳
console.log(老刘); // 刘能
console.log(小赵); // 赵四
console.log(小宋); // 宋小宝
```

2.对象解构赋值

```
// 定义对象
const zhao = {
  name: '赵本山',
  age: '不详',
  xiaopin: function() { 
    console.log("我可以演小品");
  }
};

// 对象解构赋值（按属性名匹配）
//let { name, age, xiaopin } = zhao;

// 输出结果
//console.log(name); // 赵本山
//console.log(age);  // 不详
//console.log(xiaopin);  // 调用的方法
//xiaopin(); // 调用出方法，输出对应内容（我可以演小品）

//简便写法
let {xiaopin} = zhao
xiaopin();
```

3.浅拷贝中实现解构赋值

```
// 原数组
const Arr1 = [1, 2, [3, 4]];

// 解构赋值实现浅拷贝（等效于 [...Arr1]）
const [a, b, c] = Arr1;
const Arr2 = [a, b, c];

// 验证基本类型拷贝：修改副本不影响原数组
Arr2[0] = 100;
console.log(Arr1[0]); // 1（原数组基本类型不变）
console.log(Arr2[0]);   // 100（副本被修改）

// 验证引用类型浅拷贝：修改嵌套数组会影响原数组
Arr2[2].push(5);
console.log(Arr1[2]); // [3, 4, 5]（原数组嵌套内容被修改）
console.log(Arr2[2]);   // [3, 4, 5]（副本嵌套内容同步变化）
```



六、扩展运算符

```
1. 数组的合并 情圣  误杀  唐探
        const kuaizi = ['王太利','肖央'];
        const fenghuang = ['曾毅','玲花'];
        //const zuixuanxiaopingguo = kuaizi.concat(fenghuang);//直接连接
        const zuixuanxiaopingguo = [...kuaizi, ...fenghuang]; //数组合并逗号分隔参数序列
        console.log(zuixuanxiaopingguo);

2. 数组的克隆
        const sanzhihua = ['E','G','M'];
        const sanyecao = [...sanzhihua];  
        console.log(sanyecao);//['E','G','M']
        //这个拷贝数组中如果有引用数据类型的话也是浅拷贝

3. 将伪数组转为真正的数组
        const divs = document.querySelectorAll('div');
        const divArr = [...divs];
        console.log(divArr);// arguments
```

七、模板字符串

1.声明方式

ES5：仅支持单引号（'）或双引号（"）声明，示例：

```
const str1 = '这是单引号字符串';
const str2 = "这是双引号字符串";
```

ES6：新增反引号（`）声明模板字符串，示例：

```
const templateStr = `这是模板字符串`;
```

```
2. 内容中可以直接出现换行符
        let str = `<ul>
                    <li>沈腾</li>
                    <li>玛丽</li>
                    <li>魏翔</li>
                    <li>艾伦</li>
                    </ul>`;
 3. 变量拼接
        let lovest = '魏翔';
        let out = `${lovest}是我心目中最搞笑的演员!!`;
        console.log(out);
```



八、import
ES6静态模块：

模块导入方式：在入口文件或模块文件中写大量 import 语句，不管模块是同步调用还是未来使用，都会一股脑将模块导入。
存在的问题：不能实现按需加载（懒加载），会对效率产生一定影响。

ES11 动态 import：

优势：可以实现按需下载、按需加载，用到时再加载。

```
// 整体导入
import * as m from './hello.js';
// 按需导入
import { hello } from './hello.js';
```

演示步骤：
HTML 文件：添加一个 type 为 module 的 script 标签，指向入口文件；添加一个 ID 为 BTN 的按钮。

```
// 1. 静态导入（解析时加载hello.js）
import { hello as staticHello } from './hello.js';

// 绑定静态导入按钮事件
document.getElementById('staticBtn').addEventListener('click', () => {
  staticHello(); // 直接调用静态导入的方法
});

// 2. 动态导入（点击时才加载hello.js）
document.getElementById('dynamicBtn').addEventListener('click', async () => {
  // 运行时加载模块，返回Promise
  const dynamicModule = await import('./hello.js');
  dynamicModule.hello(); // 调用动态导入的方法
});
```

入口文件：获取按钮元素，为按钮绑定点击事件；创建一个 hello.js 文件，在其中定义一个 hello 函数并使用 alert 弹出欢迎语，将该函数通过 export 对外暴露。
