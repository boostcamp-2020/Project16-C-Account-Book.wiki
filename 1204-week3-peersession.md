# ✨ 3주차 피어세션
- `A조` : 박상신
- `B조` : 정지찬, 권예지
- `C조` : 윤영우, 박재윤
<br />

### 수입/지출 구분
- field 따로 만들어주셨음
<br />

### Join?
- populate
<br />

### 가계부 가져오는 범위
- 해당 월
- 기간 별
    - 한계는? 아직은 없으심!
    - 달력을 기간으로 보여주는 부분으로 계획 중이심..! (달 단위 X)
- 전체 (통째로!!)
    - 네트워크 통신 최소화
<br />

### redux
- slice 파일: reducer, loader
- containers : 상태변화 감지, dispatch
- presentational: container 에서 상태 가져와서 화면 보여주는 view 부분
- 불변성을 지키기 위해서 Immutable을 사용해서 스프레드 연산자 대신 사용하시려고 계획
<br />

### mobx
- 클래스 -> 함수형으로 바꿔서 사용하시는 중
- 대부분이 클래스로 설명이 되어있어서 바꾸시는데 힘드시겠..
<br />

### mobx-react - useObserver
- Observable -> store 느낌
- Observer -> 관리하는 녀석(?)
<br />

### userId, accoutbookId
- user 관련된 것은 token에서 복호화해서 사용하고 계심
- accoutbookId -> store에 저장, API 에는 API 주소에 포함되게 하셨음 (params에!!)
- filter 정보는 query string에!
<br />

### 문자 내역 파싱
- 정규식으로 처리해야하지 않을까?!
- 문자 양식이 있는 것 같음!!
- text 붙여넣기하면 파싱해주는 느낌으로 구현해보자!
<br />

### N-screen
- 반응형으로 이해 ✔
<br />

### 자금 관리
- 수기 작성보다는 은행과 연동해서 자동으로 내역이 갱신되는데!
    - 이런 자금 관리도 할 수 있으면 좋겠다고 초반에 기획을 하셨음
    - 그런데 DB가 엄청 복잡해진다!!!
    - 은행쪽 관련 DB도 필요하고...
    - 자금 관리를 다 하기에는 5주 안에 빠듯하지 않을까? 생각하셨음