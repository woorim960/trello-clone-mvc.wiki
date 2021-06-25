# API 명세
* <a href="#-홈">홈</a>
   * <a href="#전체-조회">전체 조회</a>
* <a href="#-리스트">리스트</a>
   * <a href="#리스트-추가">추가</a>
* <a href="#-카드">카드</a>
   * <a href="#카드-추가">추가</a>
   * <a href="#카드-1개-수정">1개 수정</a>
   * <a href="#카드-2개-수정">2개 수정</a>
   * <a href="#카드-삭제">삭제</a>
* <a href="#-에러-응답">에러 응답</a>
   * <a href="#404">404</a>

<br>

## 🏡 홈
### 전체 조회
> 홈 화면에서 조회될 전체 데이터를 응답한다.  
**URL:** ```/api/home```  
**METHOD:** ```GET```

* Response
   * **Status:** ```200 OK```
   * **Content-Type:** ```application/json``` 
```js
{
   lists: [{
      no: 13,
      title: "ToDo",
      cards: [{
         no: 1,
         content: "1일 1커밋"
      }, {
         no: 3,
         content: "문서 정리"
      }]
   }, {
      no: 21,
      title: "InProgress",
      cards: [{
         no: 2,
         content: "1일 1회화"
      }, {
         no: 3,
         content: "API 명세 정리"
      }]
   }]
}
```

<br>

## 📑 리스트
### 리스트 **추가**
> **URL:** ```/api/list```  
**METHOD:** ```POST```

* Request
   * **Content-Type:** ```application/json```
```js
{
   title: "ToDo"
}
```

* Response
   * **Status:** ```201 Created```
   * **Content-Type:** ```application/json```
```js
{
   result: "success",
   no: 1
}
```

<br>

## 🔖 카드
### 카드 **추가**
> **URL:** ```/api/card```  
**METHOD:** ```POST```

* Request
   * **Content-Type:** ```application/json```
```js
{
   listNo: 1,
   content: "1일 1커밋"
}
```

* Response
   * **Status:** ```201 Created```
   * **Content-Type:** ```application/json```
```js
{
   result: "success"
}
```

<br>

### 카드 1개 **수정**
> **URL:** ```/api/cards/:no```  
**METHOD:** ```PUT```

* Request
   * **Content-Type:** ```application/json```
```js
{
   listNo: 1,
   content: "1일 1회화"
}
```

* Response
   * **Status:** ```204 No Content```

<br>

### 카드 2개 **수정**
두 개의 카드 중 Drag된 노드의 **position**이 더 큰 경우에만 해당 API를 이용하도록 구현해야 한다.
> **URL:** ```/api/cards```  
**METHOD:** ```PUT```

* Request
   * **Content-Type:** ```application/json```
```js
{
   nos: [1, 3], // 서로 position이 바뀐다.
   positions: [5, 2], // nos의 노드 ID 순서와 동일해야 한다. -> ex) 1:5, 3:2 가 서로 짝을 이뤄야 함.
   listNo: 2, // Drag된 노드의 리스트 ID
   content: "1일 1회화"
}
```

* Response
   * **Status:** ```204 No Content```

<br>

### 카드 **삭제**
> **URL:** ```/api/cards/:no```  
**METHOD:** ```DELETE```

* Response
   * **Status:** ```204 No Content```

<br>

## 🚫 에러 응답
### 404
> (1) 존재하지 않는 URL에 접근했을 때  
(2) 존재하지 않는 데이터에게 CRUD를 시도할 때 등
   * **Status:** ```404 Not Found```
   * **Content-Type:** ```application/json```
```js
{
   result: "error"
   msg: "존재하지 않는 리소스입니다."
}
```

<br>