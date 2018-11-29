
## 자바스크립트는
 >##### - 1995년 넷스케이프(Netscape)의 Brendan Eich에 의해 개발된 언어이고, </br>
 >#####   &ensp; Mocha -> LiveScript -> JavaScript 의 네이밍 변천사를 갖고 있다.
 >##### - 1997년 ECMA 표준이 되었고 공식적인 명칭은 ECMAScript 이다.
 >##### - 1개의 코어와 2개의 모델로 이루어져있다( ECMAScript + BOM(Browser Object Model) + DOM(Document Object Model) ).

## ECMAScript Editions
 >##### - ECMAScript 는 종종 ES로 축약된다.

| Ver | Official Name         | Desc |
| --- | --------------------- | ---- |
| 1   | ECMAScript 1 (1997)   | 초판 |
| 2   | ECMAScript 2 (1998)   | Editorial changes only |
| 3   | ECMAScript 3 (1999)   | `정규표현식`,&nbsp; `try/catch` 추가 |
| 4   | ECMAScript 4          | Never released |
| 5   | ECMAScript 5 (2009)   | JSON 지원, `String.trim()`,&nbsp; `Array.isArray()`,&nbsp; `엄격 모드`,&nbsp; `배열 반복 메소드` 추가 |
| 5.1 | ECMAScript 5.1 (2011) &emsp;&emsp;&emsp;&emsp;&emsp; | Editorial changes |
| 6   | ECMAScript 2015       | `let 과 const`,&nbsp; `Array.find()`,&nbsp; `Array.findIndex()`,&nbsp; `기본 매개 변수 값` 추가 |
| 7   | ECMAScript 2016       | `지수 연산자(**)`,&nbsp; `Array.prototype.includes` 추가 |
| 8   | ECMAScript 2017       | `Shared Memory`,&nbsp; `Async functions`,&nbsp; `string padding`,&nbsp; `new Object properties` 추가 |
| 9   | ECMAScript 2018       | `rest/spread properties`,&nbsp; `Asynchronous iteration`,&nbsp; `Promise.finally()`,&nbsp; `RegExp` 추가 |
| 10  | ECMAScript 2019       |  |

## ES6 (ES2015)

> 간단한 설명

 | name | desc |
 |:----:| ---- |
 | var | 변수(variable)의 앞 3글자를 딴 것으로 변수 선언 시 사용 |
 | const | 상수를 선언할 때 사용 |
 | let | 기존 var 와 같지만, 블록 단위 scope + TDZ 존재의 차이 |
 | Lexical Scope | 변수나 함수가 정의된 곳의 context 사용 |
 | Dynamic Scope | 변수나 함수가 불려진 곳의 context 사용 |

### 1. 호이스팅이 사라진 것 같은 효과
 - 함수 단위 scope / 블록 단위 scope
   + 함수 단위 scope (var)
   + 블록 단위 scope (const/let)

 - ES6(const/let) 가 ES5(var) 와는 달리
   + 별도의 블록 스코프가 생성되어 해당 영역으로 들어간다.
   + 블록 스코프 안에서 호이스팅이 일어난다.
   + 호이스팅은 되지만 초기화되기 전까지는 TDZ(Temporal Dead Zone) 에 존재하게 된다.
   + 초기화 되기 전, TDZ 에 존재하는 변수에 접근하려 한다면 TDZ 에 의해서 에러를 뿜어낸다.
   + 초기화 되는 순간, TDZ 에서 빠져나오게 된다.

 | 순서 | var      | let/const | desc |
 |:---:| --------- | --------- | ---- |
 | 1 | 선언 & 초기화 | 선언 |  |
 | 2 | 할당 | TDZ |  |
 | 3 |  | 초기화 | 코드 실행이 변수가 실제 있는 위치에 도달 & <br>변수가 메모리에 할당되며 undefined로 초기화되는 과정 |
 | 4 |  | 할당 |  |

 - 아마 ES5 레거시 환경(var) 때문에 호이스팅은 살려둬야 했고, 이로 인한 오류를 줄이고자 ES6 환경에서는 TDZ 를 만들어 두 가지 요구사항을 동시에 충족시킨 것 같다.

```
ex 1)

{
  let x = 10;
  let print = () => {
    console.log(x); // 10
  };
  print();
}
```

```
ex 2) 블록 내에서 호이스팅은 되었지만 TDZ 에 접근하여 에러 뿜어냄

{
  let x = 10;
  let print = () => {
    console.log(x); // Uncaught ReferenceError: x is not defined
    let x = 15;
  };
  print();
}
```


### 2. 화살표 함수 (Arrow function)
 - Lexical Scope 로써 this 를 동적으로 바인딩하지 않아도 된다.<br>
   즉, 자신만의 this 를 생성하지 않고 자신을 포함하고 있는 context 의 this 를 이어 받는다.

```
 ex) ES5

  var cnt = 3;
  arr.map(function(x) { return x * this.cnt; }.bind(this));

 ex) ES6

  const cnt = 3;
  arr.map(x => x * cnt);
```
 - 매개변수에 default 값 적용 가능
```
 ex)

 const printMsg = (msg = 'hello') => { console.log(msg); };
```
 - 매개변수에 rest 파라미터(...)를 사용하여 가변인자들을 함수 내부에 배열로 전달할 수 있다.
```
 ex)

 const sum = (...args) => args.reduce((pre, cur) => pre + cur);
 sum(1, 2, 3, 4);
```


### 3. 모듈화 지원
 - ES6 모듈을 지원하지 않는 브라우저에서 사용하기 위해서는 SystemJS, RequireJS 등의 모듈 로더 또는 Webpack 등의 모듈번들러를 사용하여야 한다.

 |        | desc |
 | ------ | ---- |
 | import | 모듈을 불러올 때 사용한다 |
 | export | 변수, 함수, 클래스를 외부의 스크립트로 모듈화 할 때 사용한다 |

```
ex 1) Module.js

const a = 1;
const b = 2;
export { a };
export const c = 3;
export default b;

ex 2) Main.js

import d, { a, c as k } from './Module';
console.log(a, d, k); // 1, 2, 3

ex 3) Main.js

import * as module from './Module';
console.log(module.a, module.default, module.c); // 1, 2, 3
```


### 4. Promise
 - Promise state

 |           | 상태 | Desc |
 | --------- | ---- | ---- |
 | Pending   | 대기 | 아직 약속을 수행 중인 상태<br>(new Promise 가 생성된 직후부터 resolve 혹은 reject 가 호출되기 전까지) |
 | Fulfilled | 이행 | 약속이 지켜진 상태 |
 | Rejected  | 실패 | 약속이 지켜지지 못한 상태 |
 | Settled   | 종료 | 약속이 지켜졌든 안지켜졌든 일단 결론이 난 상태 |

 - Promise 객체에는 아래와 같은 API 가 존재한다.

 |       | Desc |
 | ----- | ---- |
 | then  | Promise 객체에는 정상적으로 비동기 작업이 완료되었을 때 호출 |
 | catch | promise error 를 처리 |
 | all   | 여러 promise 들이 모두 완료될 때, 실행하기 위해 사용 |
 | race  | 여러 promise 들 중, 제일 먼저 완성된 결과 하나 |

```
ex 1) ES5

loadFile('f1', function() {
  loadFile('f2', function() {
    loadFile('f3', function() {
      loadFile('f4', function() {
        console.log('작업완료...');
      });
    });
  });
});

ex 2) ES6 Promise

const promise1 = (flag) => {
  return new Promise((resolve, reject) => {
    // 비동기를 표현하기 위해 setTimeout 함수를 사용 
    window.setTimeout(() => {
      if (flag) {
        // 첫번째 Promise 완료
        resolve("완료"); // Fulfilled(이행)
      } else {
        reject("실패""); // Rejected(실패)
      }
    }, 3000);
  }
}

const promise2 = (flag) => {
  return new Promise((resolve, reject) => {
    window.setTimeout(() => {
      if (flag) {
        // 두번째 Promise 완료
        resolve("완료"); // Fulfilled(이행)
      } else {
        reject("실패""); // Rejected(실패)
      }
    }, 3000);
  }
}

// promise start
promise1(true)
  .then((msg) => {
    console.log(msg); // 성공 시
  }, (errorMsg) => {
    console.error(errorMsg); // 실패 시
  })
  .catch(() => {
    console.log('Error 발생'); // 체이닝 중간에 Error 발생 시, catch 로 잡을 수 있다.
  })
  .then((msg) => {
    console.log(msg)
  });

// all
Promise.all([promise1(), promise2()]).then(function (values) {
  console.log("모두 완료", values);
});

// race
Promise.all([promise1(), promise2()]).then(function (values) {
  console.log("제일 먼저 완성된 결과 하나", values);
});
```



### 5. Default, Rest 파라미터
 - 


### 6. 해체 할당, Spread 연산자
 - 


### 7. 템플릿 리터럴
 - 




## ES2017/ES8

> 간단한 설명

- async/await
- Shared Memory and Atomics
- 객체 객체의 좀더 심화된 메소드가 등장했습니다. Object.keys()에 대응되는 메소드인 Object.values(), Object.keys()와 Object.values()를 합쳐 놓은 Object.entries(), Object.getOwnPropertyDescriptor의 복수 형태인 Object.getOwnPropertDescriptors()로써 상속받지 않은 속성들의 설명만 보여줍니다.
- 문자열 단순 편의기능이 추가되었습니다. 문자열 앞부분에 공백을 넣어 자리수를 맞춰주는 String.padStart(), 문자열 뒷부분에 공백을 넣어 자리수를 맞춰주는 String.padEnd()
- 매개변수 마지막에 콤마를 붙이는걸 허용


## ES2018/ES9

> 간단한 설명

- RegExp improvement


## ES2019/ES10

> 간단한 설명

- Optional catch binding catch 파라미터 생략 가능
- JSON Superset extend ECMA-262 syntax into a superset of JSON


참고 TC39: Finished Proposals