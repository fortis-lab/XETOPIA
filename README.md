<div align="center">

<img src=".github/readme/opening.jpg" alt="오프닝의 한 장면: 수학에서 x는 ‘아직 모르는 수’를 뜻한다" width="100%">

# XETOPIA

**AI가 평생의 문제를 몇 시간 만에 풀어 버린 날,<br>수학자 X는 무엇을 해야 할까?**

꿈속 다섯 맵을 지나며 퍼즐을 풀고 그 답을 찾아가는, 고등학교 축제 부스용 수학 퍼즐 게임입니다.

<a href="https://fortis-lab.github.io/XETOPIA/"><img src=".github/readme/button-play.svg" alt="웹에서 바로 하기" height="52"></a>&nbsp;&nbsp;<a href="https://github.com/fortis-lab/XETOPIA/releases/latest"><img src=".github/readme/button-windows.svg" alt="Windows용 받기" height="52"></a>

현재 배포판은 **v0.3.1**(2026-12-07, 축제용 임시 최종판)입니다.

[어떤 게임인가요](#어떤-게임인가요) · [실행과 설치](#실행과-설치) · [조작법](#조작법) · [문제가 생기면](#문제가-생기면) · [만든 방식과 AI 에이전트 설계](#만든-방식-사람이-정하고-ai-에이전트가-만든다) · [배포 이력](#배포-이력) · [개발자용 안내](#개발자용-안내)

</div>

---

## 어떤 게임인가요

수학에서 x는 ‘아직 모르는 수’입니다. 주인공 X는 평생 붙들어 온 문제를 AI가 몇 시간 만에 풀어 버린 수학자예요. X는 꿈속 맵을 하나씩 지나며 맵마다 한 가지 질문을 품고, 퍼즐과 짧은 영상 속에서 **“이제 수학자는 무엇을 해야 하는가”** 를 스스로 깨달아 갑니다.

| | 맵 | 푸는 것 | X가 품는 질문 |
|:-:|---|---|---|
| <img src=".github/readme/map-gyaru.jpg" alt="갸루의 거리" width="150"> | **1 · 갸루의 거리** | 수수께끼, **스도쿠** | AI가 증명을 다 하면 우리는 무슨 가치가 있을까? |
| <img src=".github/readme/map-island.jpg" alt="무인도" width="150"> | **2 · 무인도** | 퀴즈, **전력망** | 기계가 더 잘하면 막아야 할까? |
| <img src=".github/readme/map-ice.jpg" alt="아이스" width="150"> | **3 · 아이스(얼음길)** | 퀴즈, **아카리** | 이 수학, 어디에 쓰는 거야? |
| <img src=".github/readme/map-horror.jpg" alt="공포의 성당" width="150"> | **4 · 공포의 성당** | 퀴즈 장치들 | 증명 하나에 모든 걸 거는 수학, 괜찮을까? |
| <img src=".github/readme/map-boss.jpg" alt="보스 방" width="150"> | **보스 · 빛을 가둔 파수꾼** | 모은 빛으로 겨루기 | 못 믿는다 · 못 읽는다 · 의미 없다 |

이기면 엔딩을 볼 수 있습니다. 답은 직접 확인해 보세요.

## 무엇을 할 수 있나요

<table>
<tr>
<td width="33%" valign="top">

**🧭 탐험**<br>
걷고 점프하고 사다리를 오르며 열쇠를 줍고 상자를 엽니다. 장치에 다가가 <kbd>E</kbd>를 누르면 퍼즐이 열립니다.

</td>
<td width="33%" valign="top">

**🧩 처음이어도 배우는 퍼즐**<br>
스도쿠·전력망·아카리는 소개 → 규칙 → 연습 → 실전 순서입니다. 무엇을 누를지 미리 보여 주고, 원리는 애니메이션으로 보여 줍니다.

</td>
<td width="33%" valign="top">

**❤️ 하트 규칙**<br>
실전 실패, 맞은 피해, 퀴즈 오답이 모두 하트 하나로 묶입니다. 하트가 0이 되면 그 맵 처음부터 다시 합니다.

</td>
</tr>
<tr>
<td valign="top">

**⚔️ 보스전**<br>
맵에서 모은 빛을 <kbd>Q</kbd>로 합쳐 쓰고 <kbd>F</kbd>로 휘둘러 싸웁니다. 파수꾼은 세 단계로 공격합니다.

</td>
<td valign="top">

**🎬 영상 25편(약 7분)**<br>
종이를 겹친 듯한 그림의 짧은 영상이 맵 사이사이에 나옵니다. 성우 없이 큰 자막과 음악·효과음으로 전하고, 사람은 등장하지 않습니다.

</td>
<td valign="top">

**🔊 소리**<br>
시작 전에 영상·음악·효과음을 차례로 들어 보고 크기를 맞춥니다. 영상 중에도 맵 음악이 작게 이어지고, <kbd>M</kbd>으로 언제든 끄고 켭니다.

</td>
</tr>
</table>

오프닝, 맵 이동 3편, 보스 입장, 엔딩까지 영상 6편은 처음 한 번 끝까지 봅니다. 나머지는 오른쪽 아래 **건너뛰기**나 <kbd>Esc</kbd>로 넘길 수 있습니다.

<img src=".github/readme/films.jpg" alt="영상 장면: 갸루, 무인도의 뉴턴, 아이스의 60년, 공포의 성당의 4색 정리" width="100%">

| 첫 맵 · 갸루의 거리 | 시작 전 소리 확인 |
|:-:|:-:|
| <img src=".github/readme/first-map.jpg" alt="갸루의 거리 플레이 화면"> | <img src=".github/readme/sound-check.jpg" alt="소리 크기를 맞추는 시작 화면"> |

## 실행과 설치

<table>
<tr>
<th width="33%">🌐 웹</th>
<th width="33%">🪟 Windows</th>
<th width="33%">🛠️ 소스</th>
</tr>
<tr>
<td valign="top">설치 없음<br>크롬·엣지, 키보드와 마우스<br>하는 동안 인터넷 필요</td>
<td valign="top">압축만 풀기, 오프라인<br>64비트 Windows<br>빈 공간 약 350MB</td>
<td valign="top">Node.js와 Git<br>코드를 보거나 고칠 때<br>빈 공간 2.2GB 이내</td>
</tr>
<tr>
<td align="center"><a href="#1-웹에서-하기"><b>1. 웹에서 하기 ↓</b></a></td>
<td align="center"><a href="#2-windows에서-받아서-하기"><b>2. Windows에서 받아서 하기 ↓</b></a></td>
<td align="center"><a href="#3-소스에서-실행하기"><b>3. 소스에서 실행하기 ↓</b></a></td>
</tr>
</table>

어느 방법이든 화면은 인터넷 창(브라우저) 안에서 열립니다. 휴대폰·태블릿에서는 첫 화면까지만 볼 수 있습니다.

### 1. 웹에서 하기

1. 크롬이나 엣지에서 **[fortis-lab.github.io/XETOPIA](https://fortis-lab.github.io/XETOPIA/)** 를 엽니다.
2. 첫 화면의 **소리 들어 보기**로 영상·음악·효과음 크기를 맞춥니다. 조용한 곳이면 **소리 없이 하기**를 누릅니다.
3. **시작하기**를 누르고 <kbd>A</kbd> <kbd>D</kbd>(또는 <kbd>←</kbd> <kbd>→</kbd>)로 걸어 갑니다.

설치나 가입은 없습니다. 진행은 저장되지 않으며, 새로고침하면 첫 맵부터 다시 시작합니다.

### 2. Windows에서 받아서 하기

인터넷 없이 끝까지 할 수 있는 판입니다. 컴퓨터에 설치되는 것은 없고, 지울 때는 압축을 푼 폴더를 지우면 됩니다.

1. **[최신 배포판](https://github.com/fortis-lab/XETOPIA/releases/latest)** 페이지 아래쪽 **Assets**에서 `XETOPIA-<판>-Windows.zip`(약 142MB)을 받습니다.
2. 받은 ZIP을 오른쪽 버튼으로 누르고 **모두 압축 풀기** → **압축 풀기**를 누릅니다.
3. 압축을 푼 폴더에서 **XETOPIA 시작.exe**를 두 번 누릅니다.
4. **Windows의 PC 보호** 창이 뜨면 **추가 정보** → **실행**을 누릅니다.
5. 검은 창과 함께 기본 인터넷 창이 열립니다. 소리 크기를 맞추고 **시작하기**를 누릅니다.
6. 다 하면 **검은 창을 닫습니다.** 검은 창이 게임을 띄워 주는 작은 서버라서, 닫으면 게임도 꺼집니다.

| 2 · 오른쪽 버튼 → 압축 풀기 | 4 · PC 보호 창에서 추가 정보 |
|:-:|:-:|
| <img src="release/v0.3.1/guide/extract.png" alt="ZIP 파일 오른쪽 버튼 메뉴의 압축 풀기" width="360"> | <img src="release/v0.3.1/guide/smartscreen.png" alt="Windows의 PC 보호 창과 추가 정보 링크" width="300"> |

> [!IMPORTANT]
> ZIP 안에서 바로 실행하면 열리지 않습니다. 꼭 **모두 압축 풀기**를 먼저 하세요.
> PC 보호 창은 이 프로그램에 코드 서명이 없어서 처음 한 번 나오는 안내입니다(영어 Windows에서는 More info → Run anyway).

검은 창에는 게임 주소(예: `http://127.0.0.1:5173/`)가 나옵니다. 5173번을 다른 프로그램이 쓰고 있으면 다음 빈 번호를 알아서 고릅니다. 인터넷 창이 열리지 않으면 그 주소를 직접 입력하세요. 배포판 ZIP 안의 `시작하기.txt`에도 같은 순서가 적혀 있습니다.

### 3. 소스에서 실행하기

[Node.js](https://nodejs.org/)만 있으면 됩니다. `npm install`이나 빌드는 필요 없습니다. 저장소에 빌드된 고정본과 영상·소리가 이미 들어 있기 때문입니다.

저장소에는 예전 고정본과 검수 증거까지 들어 있어서 전부 풀면 약 3GB입니다. 게임만 하려면 **`game` 폴더만** 받으세요(약 1.5GB). 이 상태로 게임·소리·영상이 모두 열리는 것을 확인했습니다.

~~~powershell
git clone --depth 1 --filter=blob:none --sparse https://github.com/fortis-lab/XETOPIA.git
cd XETOPIA
git sparse-checkout set game
node game/server.mjs
~~~

서버가 뜨면 터미널에 주소 네 개가 나옵니다. **`Xetopia 전체 게임:`** 뒤의 주소(`http://127.0.0.1:5173/checkpoints/<고정본 ID>/`)를 인터넷 창에서 엽니다. 끝낼 때는 터미널에서 <kbd>Ctrl</kbd>+<kbd>C</kbd>를 누릅니다.

| 터미널에 나오는 이름 | 여는 것 |
|---|---|
| Xetopia 전체 게임 | 처음부터 엔딩까지 하는 게임 |
| 세 퍼즐 바로 점검 | 스도쿠·전력망·아카리만 바로 열기 |
| 점검본 목록 | 예전 고정본 목록 |
| 스도쿠 단독 | 처음 만든 스도쿠 시제품 |

<details>
<summary><b>저장소 전체 받기, 다른 포트로 띄우기, 확인한 환경</b></summary>

- 저장소 전체가 필요하면 첫 줄 대신 `git clone --depth 1 https://github.com/fortis-lab/XETOPIA.git`으로 받고 `git sparse-checkout` 줄은 건너뜁니다. Git이 없으면 GitHub 화면의 **Code → Download ZIP**으로 전체를 받아 풀어도 됩니다.
- Windows에서는 저장소 폴더의 `START_XETOPIA.cmd`를 두 번 눌러도 같은 서버가 뜹니다.
- 5173번 포트를 이미 쓰고 있으면 `포트 5173 사용 중`이 나옵니다. 켜 둔 서버는 그대로 두고 다른 번호로 띄웁니다. PowerShell은 `$env:PORT=5180; node game/server.mjs`, macOS·Linux 셸은 `PORT=5180 node game/server.mjs`입니다.
- Windows의 Node 26에서 확인했습니다. macOS·Linux와 다른 Node 판은 확인하지 않았습니다(서버는 Node 기본 모듈만 씁니다).

</details>

### 조작법

| 하고 싶은 일 | 누를 곳 |
|---|---|
| 좌우로 걷기 | <kbd>A</kbd> <kbd>D</kbd> 또는 <kbd>←</kbd> <kbd>→</kbd> |
| 점프하기 | <kbd>Space</kbd> |
| 사다리 오르내리기 | <kbd>W</kbd> <kbd>S</kbd> 또는 <kbd>↑</kbd> <kbd>↓</kbd> |
| 상자 열기·장치 살펴보기 | 가까이 가서 <kbd>E</kbd> |
| 퍼즐의 칸·답 고르기 | 마우스 왼쪽 버튼 |
| 휘두르기 / 보스전에서 합친 빛 쓰기 | <kbd>F</kbd> / <kbd>Q</kbd> |
| 잠시 멈추기 / 열린 퍼즐 닫기 | <kbd>P</kbd> 또는 <kbd>Esc</kbd> / <kbd>Esc</kbd> |
| 영상 건너뛰기(첫 시청 필수 6편 제외) | 건너뛰기 버튼 또는 <kbd>Esc</kbd> |
| 소리 끄기·켜기 | <kbd>M</kbd> |

### 문제가 생기면

| 이럴 때 | 이렇게 하세요 |
|---|---|
| 🔇 소리가 안 나요 | 첫 화면에서 **소리 들어 보기**를 누릅니다. 인터넷 창은 화면을 한 번 누르기 전에는 소리를 막습니다. <kbd>M</kbd>으로 꺼 두지 않았는지도 봅니다. |
| 🛡️ ‘Windows의 PC 보호’ 창이 떠요 | **추가 정보** → **실행**. 코드 서명이 없어서 나오는 안내입니다. |
| 📦 ‘게임을 열지 못했어요’가 나와요 | ZIP을 **모두 압축 풀기**로 푼 다음, 푼 폴더에서 다시 실행합니다. |
| 🌐 인터넷 창이 안 열려요 | 검은 창(또는 터미널)에 나온 주소를 인터넷 창에 직접 입력합니다. |
| 📄 파일을 두 번 눌러 열었더니 빈 화면이에요 | `index.html`을 바로 열면(file://) 동작하지 않습니다. 반드시 exe, `START_XETOPIA.cmd`, `node game/server.mjs` 중 하나로 엽니다. |
| 🔁 처음부터 다시 하고 싶어요 | 인터넷 창을 새로고침합니다. 첫 맵부터 시작하고 영상 첫 시청 기록도 지워집니다. |
| ⏭️ 영상이 안 넘어가요 | 오프닝·맵 이동 3편·보스 입장·엔딩 6편은 처음 한 번은 끝까지 봅니다. 두 번째부터는 넘길 수 있습니다. |
| 📱 휴대폰에서 안 돼요 | 키보드와 마우스가 필요합니다. 컴퓨터에서 열어 주세요. |

## 축제 부스에서 쓸 때

> [!TIP]
> - **키보드와 마우스가 있는 컴퓨터**가 필요합니다.
> - **인터넷이 불안하면** Windows ZIP을 미리 받아 두세요. 받아 둔 판은 오프라인으로 끝까지 할 수 있습니다.
> - **다음 사람 차례**에는 인터넷 창을 새로고침하면 됩니다. 첫 맵부터 다시 시작하고 영상 첫 시청 기록도 초기화됩니다.
> - **스피커 크기**는 시작 화면의 ‘소리 들어 보기’로 맞추세요. 영상 소리가 가장 작게 나오므로 영상 소리가 잘 들리는 크기를 기준으로 합니다. 조용해야 하는 곳에서는 ‘소리 없이 하기’를 누르거나 <kbd>M</kbd>을 누릅니다.

---

## 만든 방식: 사람이 정하고, AI 에이전트가 만든다

이 게임은 제작자가 방향과 결정을 맡고, 두 AI 에이전트가 일을 나눠 만들었습니다. **Claude**는 기획·설계·검수를, **Codex**는 구현·렌더·테스트를 맡습니다. 작업마다 명세와 승인, 증거를 남겼고, 그 기록은 이 공개 저장소에 그대로 있습니다.

### 개발 방식

<table>
<tr>
<td width="33%" valign="top">

**🏆 품질이 일등**<br>
이야기·그림·소리·퍼즐의 손맛처럼 결과물을 좌우하는 판단에 사람이 집중합니다. 나머지는 모두 AI에게 넘깁니다.

</td>
<td width="33%" valign="top">

**🎙️ 말로 길게 방향을 준다**<br>
제작자가 음성 입력으로 길게 말하면, AI가 뜻을 되짚어 요약하고 문서로 정리합니다.

</td>
<td width="33%" valign="top">

**🔍 나란히 놓고 고른다**<br>
시안은 무엇을 바꿨고 어떤 느낌을 노렸는지 밝히고, **원래 것·이전 것·이번 것**을 같은 지점에서 비교합니다.

</td>
</tr>
<tr>
<td valign="top">

**🎧 직접 해 보고 들어 본다**<br>
AI의 검토는 승인이 아닙니다. 마지막 판단은 제작자가 플레이하고 들어 본 뒤에 합니다. 대본 승인과 렌더 승인도 따로입니다.

</td>
<td valign="top">

**🔧 문제는 알아서, 결정은 물어서**<br>
확인된 문제는 AI가 고친 뒤 보고합니다. 커밋, 게임 규칙 변경, 비용이 드는 일, 중요한 예술적 결정은 승인 뒤에만 합니다.

</td>
<td valign="top">

**📝 결정은 말한 그대로**<br>
결정 원문은 [00_START_HERE.md](docs/design/00_START_HERE.md) 2절에, 취향은 ID를 붙여 [PREFERENCES.md](docs/design/PREFERENCES.md)에 한 곳씩만 적습니다.

</td>
</tr>
</table>

### AI 에이전트 설계

<img src=".github/readme/agent-design.svg" alt="AI 에이전트 설계: 제작자, Master Claude, Codex 세 줄 사이를 여덟 단계가 오간다. 1 방향 말하기, 2 명세와 승인, 3 실행 전 검사, 4 구현·렌더·측정, 5 보고서·증거, 6 검수, 7 직접 확인, 8 배포. 직접 확인에서 고칠 점이 있으면 다시 명세로 돌아간다." width="100%">

| | 누가 | 맡는 일 | 하지 않는 일 |
|:-:|---|---|---|
| 🟡 | **제작자** · 사람 | 방향, 예술적 결정, 승인, 직접 플레이와 청음 | |
| 🟣 | **Master Claude** · design (Claude Code) | 기획, 명세, 작업 분배, 예술 판단, 검수, 커밋·배포 | Codex에 맡긴 파일 고치기, 승인 없는 게임 변경 |
| 🟢 | **Codex** · engineering | 환경, 구현, 영상 렌더, 소리 측정, 테스트 | 기획·예술 판단 바꾸기, 게임 규칙 임의 변경 |
| 🎬 | **연출 스킬 5개** · Claude가 부르는 전문 지침 | 영상의 장면, 연기, 그림, 화풍, 소리를 기준에 맞춰 계획하고 검토 | 대사·길이·규칙 수정(계획과 검토만) |
| 🔎 | **서브 에이전트** · Claude가 띄우는 보조 | 긴 감시, 넓은 조사, 따로 보는 검토 | 결정 |

#### 설계에서 지킨 여덟 가지

<table>
<tr>
<td width="50%" valign="top">

**📮 1. 실행 창구는 한 곳**<br>
Codex 실행은 Master Claude만 DispatchDock으로 보냅니다. Claude는 대화를 가볍게 유지하고, 사용량이 많이 드는 생성·렌더·구현은 Codex에 맡깁니다.

</td>
<td width="50%" valign="top">

**🔏 2. 승인 범위를 해시로 고정**<br>
작업 파일(`docs/control/tasks/`)에 승인 원문, 명세·전달문 해시, 쓸 파일과 보호할 파일, 모델을 묶은 범위 해시를 남깁니다. 한 글자라도 바뀌면 다시 승인받습니다.

</td>
</tr>
<tr>
<td valign="top">

**🚦 3. 실행 전 13가지 검사**<br>
`node tools/control/cp.mjs check <ID>`가 앞선 작업, 동시 실행, 보호 파일 겹침, 모델·추론 강도, Git 상태, 비밀값까지 봅니다.

</td>
<td valign="top">

**☝️ 4. 한 번에 하나, 파일마다 담당 하나**<br>
폴더·패키지·Git 인덱스가 겹치는 작업은 동시에 돌리지 않습니다. Codex가 맡은 파일은 Claude가 고치지 않습니다.

</td>
</tr>
<tr>
<td valign="top">

**🧾 5. 증거로 검수**<br>
“다 했습니다”라는 말만으로 통과시키지 않습니다. 테스트 결과, 화면, 소리 측정값, 시안 비교를 `docs/evidence/`에 남기고 Master가 직접 봅니다.

</td>
<td valign="top">

**🎛️ 6. 모델은 작업마다 정함**<br>
Codex의 모델과 추론 강도를 작업마다 적고 기본값에 맡기지 않습니다. 정책은 [docs/control/README.md](docs/control/README.md) 10절 한 곳에만 있습니다.

</td>
</tr>
<tr>
<td valign="top">

**📚 7. 문서도 검사**<br>
현재 고정본·배포판·대본은 [docs/INDEX.md](docs/INDEX.md) 0절 한 곳에만 적습니다. `cp.mjs docs`가 문서 크기, 적힌 경로, 낡은 ‘현재’ 표시를 잡습니다.

</td>
<td valign="top">

**🔁 8. 실수는 규칙이 됨**<br>
겪은 실수는 [LESSONS.md](docs/control/LESSONS.md)에 기록 → 규칙 → 적용 → 검증 네 단계로 남겨, 다음 세션이 반복하지 않게 합니다.

</td>
</tr>
</table>

> [!NOTE]
> 공개 저장소라서 토큰·비밀번호·개인 경로는 커밋하지 않고, 파일은 이름으로만 골라 커밋합니다. 퍼즐 정답과 처음 판의 숫자는 문서·영상·기록 어디에도 적지 않습니다.

<details>
<summary><b>기록을 보는 곳 (2026-12-08 기준 숫자)</b></summary>

| 보고 싶은 것 | 위치 |
|---|---|
| 역할 정의 | [docs/roles/design.md](docs/roles/design.md), [docs/roles/engineering.md](docs/roles/engineering.md) |
| 운영 규칙, 실행 전 검사, 모델 정책 | [docs/control/README.md](docs/control/README.md) |
| 작업 파일 84개(승인 원문·상태·로그) | `docs/control/tasks/` · 영상 V 31, 환경·도구 E 19, 소리 A 10, 통합·배포 I 9, 결정 D 8, 게임 G 7 |
| 명세와 보고서 | `docs/specs/` |
| 검수 증거 | `docs/evidence/` |
| 제작자의 결정 원문, 작업 취향 35개 | [00_START_HERE.md](docs/design/00_START_HERE.md) 2절, [PREFERENCES.md](docs/design/PREFERENCES.md) |
| 교훈 20개 | [LESSONS.md](docs/control/LESSONS.md) |
| 문서 전체 안내 | [docs/INDEX.md](docs/INDEX.md) |

</details>

---

## 배포 이력

| 판 | 날짜 | 달라진 점 |
|---|---|---|
| **[v0.3.1](https://github.com/fortis-lab/XETOPIA/releases/tag/v0.3.1)** · 최신 | 2026-12-07 | 시작 전 소리 확인 화면. 퀴즈 정답 뒤 영상 때문에 잘리던 상자·보상 소리를 영상이 끝난 뒤 들려줌. 스도쿠 안내 말풍선이 모서리 칸을 가리지 않게 고침 |
| [v0.3.0](https://github.com/fortis-lab/XETOPIA/releases/tag/v0.3.0) | 2026-12-07 | 영상 25편을 새 이야기·새 그림(종이를 겹친 화풍)·새 소리로 교체. 영상 동안 맵 음악이 이어짐. 갸루 첫 퀴즈·아카리 안내를 다듬음 |
| [v0.2.0](https://github.com/fortis-lab/XETOPIA/releases/tag/v0.2.0) | 2026-12-05 | 셀 그림 영상 25편을 게임에 넣음 |
| [v0.1.0](https://github.com/fortis-lab/XETOPIA/releases/tag/v0.1.0) | 2026-12-04 | 초판. 다섯 맵·세 퍼즐·보스·엔딩과 무음 오프닝 |

> [!NOTE]
> 아직 확인하지 못한 것: 실제 부스 스피커로 들었을 때의 크기, 다른 PC, Safari와 휴대폰 브라우저.

## 만든 재료와 크레딧

| | |
|---|---|
| ⚙️ **엔진·라이브러리** | [Phaser](https://phaser.io/) 3.90.0(MIT), 효과 라이브러리 PixelFX(MIT, `third_party/pixelfx-5294518/`). 라이선스 원문은 배포판 웹 폴더의 credits 폴더에 함께 들어 있습니다. |
| 🎵 **음악·효과음** | 게임에서 나는 소리 40개는 모두 CC0입니다. 출처 목록은 [credits/소리.txt](release/v0.3.1/web/credits/소리.txt)에 있습니다. 영상 소리도 CC0 음원과 직접 합성한 소리로 만들고 출처를 기록했습니다. 성우와 TTS(음성 합성)는 쓰지 않았습니다. |
| 🎨 **그림** | 맵 그림은 제공받은 원본 맵을 바탕으로 이미지 생성 도구로 게임용 층을 만들었습니다. 프롬프트와 원본 해시는 `game/art/provenance.json`에 있습니다. 영상 그림도 이미지 생성과 Remotion 합성으로 만들었습니다. |
| 📄 **라이선스** | 이 저장소에는 아직 라이선스 파일이 없습니다. 게임 코드·그림·영상의 재사용 조건은 정해지지 않았고, 외부 자료는 각 자료의 라이선스를 따릅니다. |

---

## 개발자용 안내

현재 고정본·배포판·대본은 [docs/INDEX.md](docs/INDEX.md) 0절 ‘현재 기준’ 표 한 곳에만 적습니다. 공통 작업 규칙은 [AGENTS.md](AGENTS.md)에 있습니다. 실행만 하려면 위의 [3. 소스에서 실행하기](#3-소스에서-실행하기)로 충분합니다.

<details>
<summary><b>📁 저장소 구조</b></summary>

| 위치 | 내용 |
|---|---|
| `game/world/` | Phaser 3.90.0·TypeScript·Vite 월드. 맵 규칙(`*-model.ts`)과 화면(`*-scene.ts`), 진행 상태(`campaign.ts`), 퍼즐 연결(`bridge.ts`), 영상 재생(`film-*.ts`), 소리 확인 화면(`sound-check.ts`) |
| `game/minigames/` | JavaScript 퍼즐. 스도쿠·전력망·아카리의 가이드와 실전, 맵 퀴즈. 확정된 가이드는 `game/minigames/guides/`에 해시로 고정 |
| `game/boss/` | 보스전 규칙과 렌더러 |
| `game/audio/` | Web Audio 소리 런타임, 이벤트 표, 영상과의 연결 |
| `game/media/film/s1/` | 게임에 들어가는 영상 25편과 음악표 |
| `game/art/` | 맵 그림과 생성 기록 |
| `game/checkpoints/<id>/` | 바로 실행할 수 있는 고정본(빌드 결과). 목록은 `game/checkpoints/index.json` |
| `game/server.mjs` | 고정본과 소리를 함께 보여 주는 로컬 서버(Node 기본 모듈만 사용) |
| `video/` | 영상 25편을 만드는 Remotion 프로젝트 |
| `release/<판>/`, `tools/release/` | 배포판 웹 폴더·안내문과, 그것을 만들고 검사하는 도구. Windows 실행 파일은 `tools/release/launcher.cjs`를 Node 단일 실행 파일로 묶은 것 |
| `tools/control/` | 작업 기록·승인·문서 검사 도구(`cp.mjs`) |
| `docs/` | 규칙·작업 명세·보고서·증거. 시작점은 [docs/INDEX.md](docs/INDEX.md) |

</details>

<details>
<summary><b>🔨 고쳐서 빌드하기</b></summary>

게임을 고치려면 월드 프로젝트의 의존성을 설치합니다. 아래 명령은 `game/world/package.json`에 있는 그대로입니다.

~~~powershell
npm --prefix game/world install
npm --prefix game/world run dev
npm --prefix game/world run build
~~~

- `dev`는 Vite 개발 서버(`http://127.0.0.1:5174/`)를 띄웁니다.
- `build`는 타입 검사 뒤 빌드합니다.
- 빌드 결과를 새 고정본으로 남기는 `npm --prefix game/world run checkpoint <id>`도 있습니다. 이 프로젝트에서는 새 고정본을 만들 때 제작자 승인을 따로 받습니다.

영상은 `video/`의 Remotion 프로젝트에서 만듭니다. 완성된 영상이 이미 `game/media/film/s1/`에 들어 있으므로 게임 실행에는 필요 없습니다. Remotion 자체의 라이선스 조건은 Remotion 쪽 안내를 따릅니다.

~~~powershell
npm --prefix video install
npm --prefix video run studio
~~~

`studio`는 Remotion Studio를 3100번 포트로 엽니다.

</details>

<details>
<summary><b>✅ 검사와 배포판 만들기</b></summary>

- 결과 파일을 덮어쓰지 않는 회귀 검사 명령은 [AGENTS.md](AGENTS.md) 6절에 있습니다.
- `npm --prefix game test`는 규칙 검사까지 돌리지만 `js-report.json`을 덮어씁니다.
- `*.playwright.js`는 브라우저 검사입니다.
- 작업 상태와 문서 검사:

~~~powershell
node tools/control/cp.mjs status
node tools/control/cp.mjs docs
~~~

배포판은 `node tools/release/build.mjs <build|zip|notes|verify-rebuild> <판> <고정본>`으로 만듭니다. 예전 판도 같은 바이트로 다시 만들 수 있는지 `verify-rebuild`로 확인합니다. GitHub Pages는 `.github/workflows/pages.yml`이 가리키는 `release/<판>/web`을 올립니다.

</details>
