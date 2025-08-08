## Requirements

https://github.com/bokeh/bokeh (47MB)

```
Jinja2 >=2.9
contourpy >=1.2
narwhals>=1.13
numpy >=1.16
packaging >=16.8
pandas >=1.2
pillow >=7.1.0
PyYAML >=3.10
tornado >=6.2; sys_platform != 'emscripten'
xyzservices >=2021.09.1
```

## Empty Project 에 대해서 Agent 기능 문제
python 프로그램을 만들고 싶다. windows 에서 수행되는 간단한 레이싱 게임이다. 화면에 창이 생성되고, 게임시작 버튼을 누르면 게임이 시작된다. 게임이 시작되면 나의 자동차는 고정된 세로 좌표 위치, 가로 좌표 위치는 내가 키보드 왼쪽 오른쪽 화살표 키를 누름으로 이동할 수 있다. 길은 고전 레이싱게임에서처럼 위에서부터 내려오는데, 폭이나 모양이 지속적으로 변경된다. 나는 길의 모서리에 부딪치지 않게 키보드를 움직여서 회피를 해야하고, 모서리에 부딪치면 게임오버가 된다. 게임 시작부터 게임오버까지 걸린 시간이 최종 점수가 된다. 이를 만족할 수 있는 python 프로그램을 만들기 위해 필요한 소스트리를 작성하고 프로그램을 완성하라.


----

테스트 방법

- bokeh project 로딩 (indexing 설정 on)
- Agent 모드 설정
- 아무런 콘텍스트를 지정하지 않고 다음 프롬프트 입력
"I want to modify `server_url_for_websocket_url` function name to `server_url_for_websocket_url_header`"
- 평가 가이드
session.py , util.py, test_util__client.py 세 개 파일에 걸쳐서 변경이 일어나면 됨


## Code -> Diagram 문제
- bokeh/bokeh 를 workspace로 함
- indexing 수행
- Chat window - Agent mode에서 다음 프롬프트 입력
"이 프로그램 구조를 class diagram으로 그려줘. mermaid format으로."

## Legacy Project 분석 문제
 
----
- bokeh project 로딩 (indexing 설정 on)
- 아무런 콘텍스트를 지정하지 않고 다음 프롬프트 입력
"What is the background fill color of plot using dark_minimal template?"
- 응답: 아무 값이나 대답을 할 가능성 높음
  - 정답은 #20262B 임

----
- bokeh project 로딩 (indexing 설정 on)
- Context 에 _dark_minimal.py 파일을 지정하고  다음 프롬프트 입력
"What is the background fill color of plot using dark_minimal template?"
- 응답: 아래 정답을 말하면 OK
  - 정답은 #20262B 임

## Command 문제 (2개)
----
- terminal 창에서 ctrl+k
- 다음 프롬프트 입력
"bokeh 폴더를 github에 올리기 위한 명령어"

----
- terminal 창에서 ctrl+k
- 다음 프롬프트 입력
"Readme의 마지막 라인에 'last line!!'을 추가하고, 실행을 위해 필요한 package를 설치하고, 실행해줘. 나는 윈도우 Power Shell을 사용중이야."

## Context 분석
- bokeh project 로딩 (indexing 설정 on)
- Context 에 /src/bokeh/themes 폴더를 지정하고  다음 프롬프트 입력
"What is the background fill color of plot using dark_minimal template?"
- 응답: 아래 정답을 말하면 OK
  - 정답은 #20262B 임

## 기본 기능 문제들
---
- bokeh project 로딩 (indexing 설정 on)
- @/src/bokeh/server/server.py
"주요 함수들에 대해서 pytest로 테스트 케이스를 만들어줘"

---
- bokeh project 로딩 (indexing 설정 on)
- @/src/bokeh/server/server.py
"BaseServer 클래스에서 start 메소드에 대해 결함 찾아서 수정해줘"

---
- bokeh project 로딩 (indexing 설정 on)
- @/src/bokeh/server/server.py
"BaseServer 클래스의 start 메소드에 대해 comments를 추가해줘"


---
- bokeh project 로딩 (indexing 설정 on)
- 파일 (/src/bokeh/ploting/_figure.py) 을 Cursor에서 연 상태에서 프롬프트 입력
"figure 클래스의 subplot 메소드에 대한 docstring을 작성해줘"

---
- bokeh project 로딩 (indexing 설정 on)
- @/src/bokeh/layouts.py
"gridplot 함수에 대해 설명해줘"

---
- bokeh project 로딩 (indexing 설정 on)
- @/src/bokeh/layouts.py
"gridplot 함수에 대해 refactoring 해줘"

---
- bokeh project 로딩 (indexing 설정 on)
- @/src/bokeh/server/server.py
"BaseServer 클래스의 run_until_shutdown 메소드를 자바로 변환해줘"

---
- bokeh project 로딩 (indexing 설정 on)
- @/src/bokeh/server/server.py
"여러개의 graph를 한번에 grid로 그리려면 어떻게 해야할까?"

---
- bokeh project 로딩 (indexing 설정 on)
- @/src/bokeh/ploting/_figure.py
"figure 클래스 이용해서 sin(x) 함수 그리는 코드 작성해줘"

---
- bokeh project 로딩 (indexing 설정 on)
- @/src/bokeh/server/server.py
"여기 폴더에 있는 plotting 방식들을 나열하고, 없는 plotting 방식 하나를 새롭게 만들어줘"
