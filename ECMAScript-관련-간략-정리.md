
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

### 1. 호이스팅이 사라진 것 같은 효과 (const / let)

 - 용어 설명
   + const 는 상수를 선언할 때 사용
   + let 은 기존 var 와 같지만, 블록 단위 scope + TDZ 존재의 차이

 - ES6(const/let) 가 ES5(var) 와는 달리
   + 별도의 블록 스코프가 생성되어 해당 영역으로 들어간다.
   + 블록 스코프 안에서 호이스팅이 일어난다.
   + TDZ(Temporal Dead Zone) 가 중간에 개입한다.

 - 
 | 순서 | var | let/const | 설명 |
 | ---- | --- | --------- | ---- |
 | 1 | 선언 & 초기화 | 선언 | |
 | 2 | 할당    | TDZ | |
 | 3 |         | 초기화 | |
 | 4 |           | 할당 | |

 |           | 1 ->         | 2 -> | 3 ->  | 4    |
 | --------- | ------------ | ---- | ----- | ---- |
 | var       | 선언 & 초기화 | 할당 |       |      | 
 | let/const | 선언          | TDZ | 초기화 | 할당 |

   + let/const 는 호이스팅은 되지만 초기화(코드 실행이 변수가 실제 있는 위치에 도달)되기 전까지는 TDZ 에 존재하게 된다.
   + 초기화(변수가 메모리에 할당되며 undefined로 초기화되는 과정)가 되기 전에 TDZ 에 존재하는 변수에 접근하려 한다면 TDZ 에 의해서 에러를 뿜어낸다
   + 초기화 되는 순간 TDZ 에서 빠져나오게 된다

코드 실행이 변수가 실제 있는 위치에 도달할 때까지 액세스할 수 없는 것이다. let/const변수가 선언된 시점에서 제어흐름은 TDZ를 떠난 상태가 되며, 변수를 사용할 수 있게 된다

 + 아마 ES5 레거시 환경(var) 때문에 호이스팅은 살려둬야 했고, 이로 인한 오류를 줄이고자 ES6 환경에서는 TDZ 를 만들어 두 가지 요구사항을 동시에 충족시킨 것 같다.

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










- 함수 단위 스코프에서 블록 단위 스코프로 변경
- this를 동적으로 바인딩하지 않는 화살표 함수
- 모듈화 지원
- 콜백 지옥에서 구원해줄 Promise
- Default, Rest 파라미터
- 해체 할당, Spread 연산자
- 템플릿 리터럴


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