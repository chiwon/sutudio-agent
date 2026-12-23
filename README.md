# su:tudio 자수 AI 연결 도구 (sutudio-agent)

Claude·Codex·ChatGPT 데스크톱 앱이 [su:tudio 자수 에디터](https://app.sutud.io/editor)를 다루게 해 주는 MCP 서버입니다. 이 컴퓨터에서 돌아가며, 서버로 도안을 보내지 않습니다.

- 에디터에 열어 둔 도안에서 고른 도형의 실 색·박기 종류를 AI 가 바꿉니다.
- SVG·사진을 열어 다다미·새틴을 정하고, 검사한 뒤 DST·PES 로 내보냅니다.
- AI 가 작업하는 도안을 에디터 화면에서 실시간으로 봅니다.

English: an MCP server that lets Claude Code, Codex and the ChatGPT desktop app digitize embroidery and edit designs open in app.sutud.io. It runs locally.

## 어떤 앱에서 쓸 수 있나요

| 앱 | 설치 방법 |
|---|---|
| Claude 데스크톱 앱 | [`sutudio.mcpb` 받기](https://github.com/chiwon/sutudio-agent/releases/latest/download/sutudio.mcpb) → 두 번 눌러 설치 |
| Claude Code | 아래 npm 설치 → `sutudio-agent install claude` |
| Codex (CLI·IDE 확장) | 아래 npm 설치 → `sutudio-agent install codex` |
| ChatGPT 데스크톱 앱 | Codex 와 설정을 같이 씁니다. `sutudio-agent install codex` |

claude.ai·chatgpt.com 웹과 휴대폰 앱에서는 아직 쓸 수 없습니다.

## Claude 데스크톱 앱

1. [`sutudio.mcpb`](https://github.com/chiwon/sutudio-agent/releases/latest/download/sutudio.mcpb)를 받아 두 번 누르고 설치합니다.
2. 설정 → 확장 → **su:tudio 자수**에서 작업 폴더를 고르고 저장합니다. SVG·사진을 두고 자수 파일을 저장할 폴더입니다. 새 빈 폴더여도 됩니다.
3. 같은 화면에서 사용 스위치를 켭니다.
4. 새 대화를 엽니다.

## Claude Code · Codex · ChatGPT 데스크톱 앱

[Node.js](https://nodejs.org) 20 이상이 필요합니다. 터미널에서:

```bash
npm install -g sutudio-agent
sutudio-agent install claude   # Claude Code
sutudio-agent install codex    # Codex, ChatGPT 데스크톱 앱
```

쓰는 앱 것만 실행하면 됩니다. 등록이 끝나면 앱을 다시 열거나 새 대화를 엽니다.

- 작업 폴더는 `문서/sutudio`(`~/Documents/sutudio`)입니다. 바꾸려면 `sutudio-agent install claude --dir ~/Desktop/자수` 처럼 적습니다.
- 이미 `sutudio` 가 등록돼 있다는 오류가 나면 `sutudio-agent uninstall claude` 뒤에 다시 등록합니다.

## 에디터에 연결하기

1. [app.sutud.io/editor](https://app.sutud.io/editor)에서 도안을 엽니다. 같은 컴퓨터의 Chrome 을 권합니다.
2. 에디터 위 막대의 **AI** 버튼을 누릅니다. 브라우저가 이 사이트의 로컬 네트워크(이 기기의 다른 앱) 접근을 물으면 **허용**을 누릅니다. 허용해야 AI 가 탭에 연결됩니다. 전에 막았다면 주소창 왼쪽의 사이트 정보 아이콘에서 로컬 네트워크 접근을 허용으로 바꿉니다.
3. 창에 나온 글(**"su:tudio의 connect_editor로 내 에디터에 연결해 줘. 코드: K7P-4MX"**)을 복사해 AI 에게 보냅니다. 코드는 5분 안에 한 번만 쓸 수 있습니다. 거꾸로 AI 에게 **"sutudio 의 connect_editor 로 연결 코드를 줘"** 라고 해서 받은 코드를 창 아래 칸에 넣고 '연결'을 눌러도 됩니다(0.1.2 이하 판은 이 방법만 되고 코드가 깁니다).
4. 연결되면 창이 저절로 닫히고 버튼이 'AI 연결됨'으로 바뀝니다. 캔버스 아래 가운데 막대에 AI 가 한 일이 보이면 됩니다.
5. 도형을 고르고 "고른 도형을 새틴으로, 실 색은 #324876 으로" 처럼 요청합니다. `⌘Z`(Windows `Ctrl+Z`) 한 번으로 되돌립니다.
6. 순서 정리·틈 메우기·박기 설정처럼 다른 도구가 필요한 일도 "이 도안의 박는 순서를 정리해 줘" 처럼 요청하면 됩니다. AI 가 도안 전체를 가져가(`pull_editor_design`) 고친 뒤 돌려보내고(`push_editor_design`), 돌려받은 변경도 `⌘Z` 한 번으로 되돌립니다. AI 가 가져간 뒤 에디터에서 직접 고치면 AI 의 변경은 적용되지 않고 AI 가 다시 가져갑니다.

AI 가 작업 폴더의 파일로 처음부터 디지타이징할 때는 "open_live_view 링크를 줘" 라고 하면 그 작업을 에디터 화면에서 볼 수 있습니다.

자세한 사용법: [AI 에이전트 연결 매뉴얼](https://app.sutud.io/manual/ai-agent)

## 업데이트 · 지우기

```bash
npm install -g sutudio-agent@latest   # 업데이트(다시 등록할 필요 없음)
sutudio-agent --version
sutudio-agent doctor                  # 등록 검사(고치려면 --fix)
sutudio-agent uninstall claude        # 또는 codex
npm uninstall -g sutudio-agent
```

Node.js 버전을 바꿨거나(nvm·fnm·Homebrew 등) 다시 깔았다면 `npm install -g sutudio-agent@latest` 다음 `sutudio-agent doctor --fix` 를 합니다. 등록에 Node 와 패키지의 경로가 들어가서, 그 경로가 바뀌면 앱이 su:tudio 를 띄우지 못합니다.

Claude 데스크톱 앱은 새 `sutudio.mcpb` 를 받아 다시 설치합니다.

## 안 될 때

- **AI 가 sutudio 도구를 모른다**: 새 대화를 열었는지, Claude 데스크톱이면 확장 스위치가 켜져 있고 작업 폴더가 있는 폴더인지 확인합니다. Claude Code·Codex 는 터미널에서 `sutudio-agent doctor` 를 실행합니다. 등록이 가리키는 Node·패키지·작업 폴더가 있는지 보고 서버를 실제로 띄워 봅니다. 문제가 나오면 `sutudio-agent doctor --fix` 가 같은 작업 폴더로 다시 등록하고, 앱을 완전히 껐다 켜면 됩니다.
- **AI 가 도구 대신 서버를 직접 띄워 연결한다**: 도구가 없는 AI 가 셸로 우회한 것입니다. 처음엔 안 되다가 되거나, 다음 요청에서 끊기거나, 남은 프로세스가 탭을 붙잡아 다른 AI 가 못 붙습니다. 에디터에서 'AI 연결됨'을 눌러 끊고, 위처럼 `sutudio-agent doctor --fix` 로 등록을 고친 뒤 새 대화에서 다시 연결합니다.
- **연결 코드를 붙였는데 연결되지 않는다**: AI 앱과 브라우저가 같은 컴퓨터인지, 브라우저의 로컬 네트워크 접근을 허용했는지 확인합니다. Safari·Brave 에서 막히면 Chrome 에서 시도합니다.
- 문의: [Issues](https://github.com/chiwon/sutudio-agent/issues)

© su:tudio. 함께 든 오픈소스 라이선스는 `THIRD_PARTY_LICENSES.md` 에 있습니다.
