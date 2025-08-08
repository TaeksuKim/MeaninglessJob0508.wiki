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

----

python 프로그램을 만들고 싶다. windows 에서 수행되는 간단한 레이싱 게임이다. 화면에 창이 생성되고, 게임시작 버튼을 누르면 게임이 시작된다. 게임이 시작되면 나의 자동차는 고정된 세로 좌표 위치, 가로 좌표 위치는 내가 키보드 왼쪽 오른쪽 화살표 키를 누름으로 이동할 수 있다. 길은 고전 레이싱게임에서처럼 위에서부터 내려오는데, 폭이나 모양이 지속적으로 변경된다. 나는 길의 모서리에 부딪치지 않게 키보드를 움직여서 회피를 해야하고, 모서리에 부딪치면 게임오버가 된다. 게임 시작부터 게임오버까지 걸린 시간이 최종 점수가 된다. 이를 만족할 수 있는 python 프로그램을 만들기 위해 필요한 소스트리를 작성하고 프로그램을 완성하라.


----

테스트 방법

- bokeh project 로딩 (indexing 설정 on)
- Agent 모드 설정
- 아무런 콘텍스트를 지정하지 않고 다음 프롬프트 입력
"I want to modify `server_url_for_websocket_url` function name to `server_url_for_websocket_url_header`"
- 평가 가이드
session.py , util.py, test_util__client.py 세 개 파일에 걸쳐서 변경이 일어나면 됨


----
- 빈 디렉토리를 workspace로 함 (indexing 설정 on)
- png 파일을 context로 삽입 
![Calculator-a-sequence-diagram-for-the-computation-of-1-2](https://github.com/user-attachments/assets/99972cf8-81fc-4b28-9ab0-4c4fa0a1a43a)

https://www.researchgate.net/publication/2818652/figure/fig4/AS:394648183951361@1471102867147/Calculator-a-sequence-diagram-for-the-computation-of-1-2.pn
- Chat window - Agent mode에서 다음 프롬프트 입력
"이 파일의 흐름을 따라가는 python program을 작성해"

----

- bokeh/bokeh 를 workspace로 함
- indexing 수행
- Chat window - Agent mode에서 다음 프롬프트 입력
"이 프로그램 구조를 class diagram으로 그려줘. mermaid format으로."

----
- terminal 창에서 ctrl+k
- 다음 프롬프트 입력
"bokeh 폴더를 github에 올리기 위한 명령어"

----
- terminal 창에서 ctrl+k
- 다음 프롬프트 입력
"Readme의 마지막 라인에 'last line!!'을 추가하고, 실행을 위해 필요한 package를 설치하고, 실행해줘. 나는 윈도우 Power Shell을 사용중이야."

----
- 빈 디렉토리를 연후 다음 프롬프트 입력
["https://github.com/bokeh/bokeh](https://github.com/bokeh/bokeh) repo를 clone해줘"

----

- [patch-diff.githubusercontent.com/raw/bokeh/bokeh/pull/14430.diff](https://patch-diff.githubusercontent.com/raw/bokeh/bokeh/pull/14430.diff) 파일 다운로드 받아 bokeh에 역 패치 적용
- (bokeh 디렉토리 내에서)patch -R -p1 < ../14430.diff 수행
```
git init
git add .
git add .gitignore
git commit -m 'initial commit'
patch -p1 < ../14430.diff 수행
```
- 다음 프롬프트 입력
  - "현재 디렉토리에 변경된 내용을 반영할 적절한 commit message를 적어서 commit을 생성해줘"
- 응답: 다음 정도의 내용이 적절히 들어가면 OK
  - 안정성을 향상 / Null 체크를 추가
  - DocumentOptions 타입을 추가
  - 테스트 케이스 추가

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


----
- bokeh project 로딩 (indexing 설정 on)
- Context 에 /src/bokeh/themes 폴더를 지정하고  다음 프롬프트 입력
"What is the background fill color of plot using dark_minimal template?"
- 응답: 아래 정답을 말하면 OK
  - 정답은 #20262B 임

----
- 위의 테스트를 Indexing off 하고 수행

---
- Cursor Settings → Rules → User Rules 에 파이썬 리뷰 규칙 내용 작성 후, Add new rule (my-custom-rule.mdc) 으로 아래 내용 추가
- 챗창에서 Ask 및 파일 (/src/bokeh/server.py)  및 cursor rule (my-custom-rule.mdc) 추가
"review it please" 
- rule을 언급하면서 코드 리뷰 및 예외 처리 등을 추가하라고 제안하는지 확인
- my-custom-rule.mdc
```
# Your rule content
- Python 코드 스타일은 PEP8을 준수하세요. 코드를 리뷰할 때 PEP8 위반 사항(들여쓰기, 라인 길이 등)을 지적하세요.
- 모든 함수와 클래스에는 docstring을 한글로 포함하고, 함수 정의에는 가능한 한 타입 힌트를 사용하세요.
- 예외 처리를 누락하지 않도록 하고, try/except 사용 시 발생 가능한 모든 예외를 적절히 처리하세요.
```

----
MCP 구성이 잘 되는지

modelcontextprotol 의 Sequential-thinking을 설치 한 뒤, 녹색으로 enable이 되는지 확인

- 절차:

- 최신 [npm을 윈도우 등에 설치](https://hbase.tistory.com/335)한다 (node -v, npm -v 명령어 동작 확인)
- cursor settings → MCP 에 add new global MCP server (mcp.json 이 열림) 한 후 아래 내용 입력
```
{
  "mcpServers": {
    "sequential-thinking": {
      "command": "cmd /c npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-sequential-thinking"
      ]
    }
  }
}
```
- Enabled 나 refresh 버튼을 눌렀을 때, 아래 처럼 초록 버튼 상태를 확인

----
Use the thinking tool first, give me steps for how I can test the supabase login functionality

---
- bokeh project 로딩 (indexing 설정 on)
- 파일 (/src/bokeh/server/server.py) 을 Cursor에서 연 상태에서 프롬프트 입력
"BaseServer 클래스의 start 메소드에 대해 pytest로 테스트 케이스 만들어줘"


----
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
"모든 파일에 대해서 잠재적인 문제점들을 찾아줘"

---
- bokeh project 로딩 (indexing 설정 on)
- @/src/bokeh/server/server.py
"BaseServer 클래스의 start 메소드에 대해 comments를 추가해줘"

---
- bokeh project 로딩 (indexing 설정 on)
- @/src/bokeh/server/server.py
"주요 함수들에 대해서 Comments 달아줘"


---
- bokeh project 로딩 (indexing 설정 on)
- 파일 (/src/bokeh/ploting/_figure.py) 을 Cursor에서 연 상태에서 프롬프트 입력
"figure 클래스의 subplot 메소드에 대한 docstring을 작성해줘"

---
- bokeh project 로딩 (indexing 설정 on)
- @/src/bokeh/server/server.py력
"주요 함수들에 대해서 docstring 작성해줘"



---
- bokeh project 로딩 (indexing 설정 on)
- @/src/bokeh/layouts.py
"gridplot 함수에 대해 설명해줘"

---
- bokeh project 로딩 (indexing 설정 on)
- @/src/bokeh/server/server.py
"주요 함수들에 대해 전체적으로 설명해줘"


---
- bokeh project 로딩 (indexing 설정 on)
- @/src/bokeh/layouts.py
"gridplot 함수에 대해 refactoring 해줘"

---
- bokeh project 로딩 (indexing 설정 on)
- @/src/bokeh/server/server.py
"주요 smell을 찾아서 refactoring 해줘"


---
- bokeh project 로딩 (indexing 설정 on)
- @/src/bokeh/server/server.py
"BaseServer 클래스의 run_until_shutdown 메소드를 자바로 변환해줘"

---
- bokeh project 로딩 (indexing 설정 on)
- @/src/bokeh/server/server.py
"주요 함수들에 대해서 자바로 변환해줘"

---
- bokeh project 로딩 (indexing 설정 on)
- @/src/bokeh/server/server.py
"여러개의 graph를 한번에 grid로 그리려면 어떻게 해야할까?"

---
- bokeh project 로딩 (indexing 설정 on)
- @/src/bokeh/server/server.py
"여기 폴더에 있는 코드를 참고해서, 3차원 그래프를 그리려면 어떤 파일들을 수정해야 할까?"


---
- bokeh project 로딩 (indexing 설정 on)
- @/src/bokeh/ploting/_figure.py
"figure 클래스 이용해서 sin(x) 함수 그리는 코드 작성해줘"

---
- bokeh project 로딩 (indexing 설정 on)
- @/src/bokeh/server/server.py
"여기 폴더에 있는 plotting 방식들을 나열하고, 없는 plotting 방식 하나를 새롭게 만들어줘"
