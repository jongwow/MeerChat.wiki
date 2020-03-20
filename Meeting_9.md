**출석:** 김범준, 장용현, 박종우

## 날짜&장소
- 2020년 3월 20일 금요일
- 고려대학교...중국관...실패...아저씨네...실패...뚝딱...성공!
- 고려대학교 중지 카페 낢,진

## 과제점검
### 김범준
### 장용현
### 박종우

chat 들을 관리하는 rooms와 client단의 아키텍쳐 찾아보기.

> 별 내용이 없다.

## 회의Log
- chat view 연결
  - controller에서 cui로 구현되어있는 view를 구현.
  - outputChan만 구현해놓은 상태
- **cui 문제**
  - 한글이 제대로 출력되지 않는 현상
  - rune, byte, string 등 golang에 있어서 자료형 문제인 줄 알고 한참 헤맴
  - jroimartin/gocui package에 문제가 있는 것을 발견하고 deeper하게 들어감
  - 한글은 2~3byte를 차지하는데 그걸 예상해서 cell{}이란 구조 안에 제대로 cell의 index를 1씩 증가시키며 저장
  - 정작 출력할 때는 rune 일 경우(한글과 같은 character) index를 2씩 증가
  - OSS contributor가 되나 싶었지만 이미 갓갓이 extened version 개발. [링크](https://github.com/awesome-gocui)

## 과제
- 김범준: ...
- 장용현: ...
- 박종우: ...

뭐,,,다음 TOPIC 정하기?

## 다음 회의
- 장소: 고려대학교
- 날짜: 3월 미정. 장용현 결정 나는거 보고
- 내용: View 마무으리 및 다음 주제 정하기