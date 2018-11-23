
## 자바스크립트는
 >##### - 1995년 넷스케이프(Netscape)의 Brendan Eich에 의해 개발된 언어이고, Mocha -> LiveScript -> JavaScript 의 네이밍 변천사를 갖고 있다.
 >##### - 1997년 ECMA 표준이 되었고 공식적인 명칭은 ECMAScript 이다.
 >##### - 1개의 코어와 2개의 모델로 이루어져있다( ECMAScript + BOM(Browser Object Model) + DOM(Document Object Model) ).

## ECMAScript Editions
 >##### - ECMAScript 는 종종 ES로 축약된다.

| Ver | Official Name         | Desc |
| --- | --------------------- | -------------------------------------------- |
| 1   | ECMAScript 1 (1997)   | 초판 |
| 2   | ECMAScript 2 (1998)   | Editorial changes only |
| 3   | ECMAScript 3 (1999)   | `정규표현식`,&nbsp; ```try/catch``` 추가 |
| 4   | ECMAScript 4          | Never released |
| 5   | ECMAScript 5 (2009)   | JSON 지원, ```String.trim()```,&nbsp; ```Array.isArray()```,&nbsp; ```엄격 모드```,&nbsp; ```배열 반복 메소드``` 추가 |
| 5.1 | ECMAScript 5.1 (2011) | Editorial changes |
| 6   | ECMAScript 2015       | ```let 과 const```,&nbsp; ```Array.find()```,&nbsp; ```Array.findIndex()```,&nbsp; ```기본 매개 변수 값``` 추가 |
| 7   | ECMAScript 2016       | ```지수 연산자(**)```,&nbsp; ```Array.prototype.includes``` 추가 |
| 8   | ECMAScript 2017       | ```Shared Memory```,&nbsp; ```Async functions```,&nbsp; ```string padding```,&nbsp; ```new Object properties``` 추가 |
| 9   | ECMAScript 2018       | ```rest/spread properties```,&nbsp; ```Asynchronous iteration```,&nbsp; ```Promise.finally()```,&nbsp; ```RegExp``` 추가 |
| 10  | ECMAScript 2019       |  |
| &emsp;&emsp; | &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; | &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; |

## ES6 (ES2015)

> 간단한 설명

- 호이스팅이 사라진 것 같은 효과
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