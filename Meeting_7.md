**출석:** 김범준, 장용현, 박종우

## 날짜&장소
- 2020년 3월 8일 일요일 오후 12시
- 카페제이 고려대점

## 과제점검
### 김범준
rpc, cobra 호출 시 client의 init()함수가 계속 실행되는 원인 파악.

### 장용현
SKIP

### 박종우
SKIP

## 회의Log
v3 브랜치에서 refactoring 진행.

- client args를 분리
- 기존 구조(roomManager, room, connection)를 개선하여 새로운 구조(roomManager, room)으로 변경.
- - RoomManager는 Room를 `map[*room]*chan` 로 관리.
- - Room은 기존의 Connection의 기능을 포함하게 됨.

**문제점**: Listener 부분을 어떻게 처리해야할 지 모르겠음. 
  - 필요한 함수만 room으로 넘겨서 할지, 
  - interface를 선언해 interface를 넘겨서 할지, 
  - for문으로 channel을 감시할지, 

## 과제
- 김범준: ...
- 장용현: ...
- 박종우: ...

#### 문제점 생각해보고 해결방법 생각해보기
#### 앞으로 refactoring할 것들 생각해보기


## 다음 회의
- 장소: 고려대학교
- 날짜: 3월 13일 오후 12시