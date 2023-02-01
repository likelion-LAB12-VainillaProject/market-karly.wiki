## 📌 Naming Convention

<a href = "https://github.com/likelion-LAB12-VainillaProject/market-karly/wiki/0201-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98%EA%B3%BC-BEM-%EC%A0%95%EB%A6%AC">BEM과 코드 통합을 위한 노력과 더 많은 할 일</a>


- https://tech.elysia.land/%EB%84%A4%EC%9D%B4%EB%B0%8D-%EC%BB%A8%EB%B2%A4%EC%85%98-bem-b291ba7bff01
- https://nykim.work/15

1. 변수, 함수, 인스턴스를 작성할 때는 Camel Case(카멜 케이스)를 사용합니다.

```
ex) CamelCase
```

   <br>
2. 글자의 길이는 **20자 이내**로 제한합니다.<br>(4 단어 이상이 들어가거나, 부득이하게 20자 이상이 되는 경우 팀원과의 상의를 거칩니다.)<br> 
<br>   
3. 함수명을 작성할 때는 동사+명사 형태로 구성합니다.

```
ex) getUserInformation(), handlerCountUp()
```

<br>
4. Class, Constructor를 작성할 때는 Camel Case(카멜 케이스)를 사용합니다.
```
ex) class MyTestCase {}
```
 <br>

5. 약칭의 사용을 지양 합니다.
```
let idx; // bad
let index; // good

let arr; // bad
let array; // good
```
## 📌 최대 tab depth의 제한
tab의 최대 depth는 4로 제한합니다. 만약 이 이상으로 depth가 깊어지면 함수를 통해 나눌 수 있도록 합니다. 그 이상으로 개선할 수 없다고 판단되는 경우, 팀원들과의 코드 리뷰를 통해 개선합니다.

```
function func () {
//tab1
if() {
//tab2
array.reduce((pre, cur) => {
//tab3
if(cur == status) {
//tab4
}
}
}
}
```

## 📌 주석 규칙

한줄은 //로 적고, 그 이상은 /** */로 주석을 작성합니다.

```
// 한 줄 주석일 때

/**
* 여러줄
* 주석일 때
*/

```
