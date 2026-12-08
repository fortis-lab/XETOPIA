<div align="center">

<img src=".github/readme/opening.jpg" alt="오프닝의 한 장면: 수학에서 x는 ‘아직 모르는 수’를 뜻한다" width="100%">

# XETOPIA

**AI가 평생의 문제를 몇 시간 만에 풀어 버린 날,<br>수학자 X는 무엇을 해야 할까?**

꿈속 다섯 맵을 지나며 퍼즐을 풀고 그 답을 찾아가는, 고등학교 축제 부스용 수학 퍼즐 게임입니다.<br>일곱 명의 팀이 AI 에이전트와 함께 만들었습니다.

<a href="https://fortis-lab.github.io/XETOPIA/"><img src=".github/readme/button-play.svg" alt="웹에서 바로 하기" height="52"></a>&nbsp;&nbsp;<a href="https://github.com/fortis-lab/XETOPIA/releases/latest"><img src=".github/readme/button-windows.svg" alt="Windows용 받기" height="52"></a>

현재 배포판은 **v0.3.1**(2026-12-07, 축제용 임시 최종판)입니다.

[어떤 게임인가요](#어떤-게임인가요) · [실행과 설치](#실행과-설치) · [조작법](#조작법) · [만든 사람들](#만든-사람들) · [만든 방식](#만든-방식) · [배포 이력](#배포-이력) · [개발자용 안내](#개발자용-안내)

</div>

---

## 어떤 게임인가요

수학에서 x는 ‘아직 모르는 수’입니다. 주인공 X는 평생 붙들어 온 문제를 AI가 몇 시간 만에 풀어 버린 수학자예요. 꿈속 맵을 하나씩 지나며 퍼즐과 짧은 영상 속에서 **“이제 수학자는 무엇을 해야 하는가”** 를 스스로 깨달아 갑니다.

| | 맵 | 푸는 것 | X가 품는 질문 |
|:-:|---|---|---|
| <img src=".github/readme/map-gyaru.jpg" alt="갸루의 거리" width="150"> | **1 · 갸루의 거리** | 수수께끼, **스도쿠** | AI가 증명을 다 하면 우리는 무슨 가치가 있을까? |
| <img src=".github/readme/map-island.jpg" alt="무인도" width="150"> | **2 · 무인도** | 퀴즈, **전력망** | 기계가 더 잘하면 막아야 할까? |
| <img src=".github/readme/map-ice.jpg" alt="아이스" width="150"> | **3 · 아이스(얼음길)** | 퀴즈, **아카리** | 이 수학, 어디에 쓰는 거야? |
| <img src=".github/readme/map-horror.jpg" alt="공포의 성당" width="150"> | **4 · 공포의 성당** | 퀴즈 장치들 | 증명 하나에 모든 걸 거는 수학, 괜찮을까? |
| <img src=".github/readme/map-boss.jpg" alt="보스 방" width="150"> | **보스 · 빛을 가둔 파수꾼** | 모은 빛으로 겨루기 | 못 믿는다 · 못 읽는다 · 의미 없다 |

이기면 엔딩을 볼 수 있습니다. 답은 직접 확인해 보세요.

<img src=".github/readme/features.svg" alt="걷고, 풀고, 겨루고, 본다. 탐험: 걷고 뛰고 사다리를 오르며 열쇠와 상자를 찾고, 장치 앞에서 E 키로 퍼즐을 연다. 배우며 푸는 퍼즐: 스도쿠·전력망·아카리를 소개, 규칙, 연습, 실전 순서로 배운다. 하트 하나로: 실전 실패·맞은 피해·퀴즈 오답이 모두 하트를 깎고, 0이 되면 그 맵을 처음부터. 보스전: 모은 빛을 Q로 합치고 F로 휘두른다. 영상 25편·약 7분: 큰 자막과 음악, 성우 없음, 꼭 볼 6편 말고는 Esc로 넘긴다. 소리: 시작 전에 크기를 맞추고 M으로 끄고 켠다." width="100%">

<img src=".github/readme/films.jpg" alt="영상 장면: 갸루, 무인도의 뉴턴, 아이스의 60년, 공포의 성당의 4색 정리" width="100%">

| 첫 맵 · 갸루의 거리 | 시작 전 소리 확인 |
|:-:|:-:|
| <img src=".github/readme/first-map.jpg" alt="갸루의 거리 플레이 화면"> | <img src=".github/readme/sound-check.jpg" alt="소리 크기를 맞추는 시작 화면"> |

## 실행과 설치

<img src=".github/readme/install.svg" alt="세 가지 방법 중 하나를 고르세요. 웹에서 바로(설치 없음, 크롬·엣지와 인터넷): 웹에서 바로 하기 버튼, 소리 들어 보기로 크기 맞추기, 시작하기. Windows용 받기(인터넷 없이 끝까지, 64비트 Windows, 약 350MB): Releases에서 Windows ZIP 받기, 오른쪽 버튼으로 모두 압축 풀기, XETOPIA 시작.exe 두 번 누르기. 소스에서 실행(Node.js, Git, 약 1.5GB): game 폴더만 받기, node game/server.mjs, Xetopia 전체 게임 주소 열기." width="100%">

<p align="center"><b>🌐 <a href="https://fortis-lab.github.io/XETOPIA/">웹에서 바로 하기</a></b> &nbsp;·&nbsp; <b>🪟 <a href="https://github.com/fortis-lab/XETOPIA/releases/latest">Windows용 받기</a></b> &nbsp;·&nbsp; <b>🛠️ <a href="#소스에서-실행">소스에서 실행</a></b></p>

어느 방법이든 게임은 인터넷 창(브라우저) 안에서 열립니다. 휴대폰·태블릿에서는 첫 화면까지만 볼 수 있습니다.

### Windows 판

> [!IMPORTANT]
> ZIP 안에서 바로 실행하면 열리지 않습니다. 꼭 **모두 압축 풀기**를 먼저 하세요.<br>
> **Windows의 PC 보호** 창은 코드 서명이 없어서 처음 한 번 나옵니다. **추가 정보 → 실행**을 누르세요(영어 Windows는 More info → Run anyway).

| 오른쪽 버튼 → 압축 풀기 | PC 보호 창에서 추가 정보 |
|:-:|:-:|
| <img src="release/v0.3.1/guide/extract.png" alt="ZIP 파일 오른쪽 버튼 메뉴의 압축 풀기" width="360"> | <img src="release/v0.3.1/guide/smartscreen.png" alt="Windows의 PC 보호 창과 추가 정보 링크" width="300"> |

함께 뜨는 검은 창이 게임을 띄워 주는 작은 서버입니다. 다 하면 검은 창을 닫으세요. 인터넷 창이 열리지 않으면 검은 창에 나온 주소(예: `http://127.0.0.1:5173/`)를 직접 입력합니다. 컴퓨터에 설치되는 것은 없어서, 지울 때는 푼 폴더만 지우면 됩니다.

### 소스에서 실행

[Node.js](https://nodejs.org/)만 있으면 되고 `npm install`도 빌드도 필요 없습니다. 게임만 하려면 **`game` 폴더만** 받으세요(약 1.5GB, 저장소 전체는 약 3GB).

~~~powershell
git clone --depth 1 --filter=blob:none --sparse https://github.com/fortis-lab/XETOPIA.git
cd XETOPIA
git sparse-checkout set game
node game/server.mjs
~~~

터미널에 나온 **`Xetopia 전체 게임:`** 뒤의 주소(`http://127.0.0.1:5173/checkpoints/<고정본 ID>/`)를 인터넷 창에서 엽니다. 끝낼 때는 <kbd>Ctrl</kbd>+<kbd>C</kbd>.

<details>
<summary><b>저장소 전체 받기 · 다른 포트 · 터미널의 다른 주소 · 확인한 환경</b></summary>

- 전체가 필요하면 `git clone --depth 1 https://github.com/fortis-lab/XETOPIA.git`으로 받고 `git sparse-checkout` 줄은 건너뜁니다. Git이 없으면 GitHub 화면의 **Code → Download ZIP**도 됩니다.
- Windows에서는 저장소 폴더의 `START_XETOPIA.cmd`를 두 번 눌러도 같은 서버가 뜹니다.
- `포트 5173 사용 중`이 나오면 켜 둔 서버는 그대로 두고 다른 번호로 띄웁니다. PowerShell은 `$env:PORT=5180; node game/server.mjs`, macOS·Linux는 `PORT=5180 node game/server.mjs`입니다.
- 터미널의 나머지 주소: **세 퍼즐 바로 점검**(스도쿠·전력망·아카리만), **점검본 목록**(예전 고정본), **스도쿠 단독**(처음 만든 시제품).
- Windows의 Node 26에서 확인했습니다. macOS·Linux와 다른 Node 판은 확인하지 않았습니다(서버는 Node 기본 모듈만 씁니다).

</details>

### 조작법

<img src=".github/readme/controls.svg" alt="키보드와 마우스로. A D 또는 ← →: 좌우로 걷기. Space: 점프. W S 또는 ↑ ↓: 사다리 오르내리기. E: 상자 열기·장치 살펴보기. 마우스 왼쪽 클릭: 퍼즐 칸·답 고르기. F: 휘두르기. Q: 보스전에서 모은 빛 쓰기. P 또는 Esc: 잠시 멈추기. Esc: 퍼즐 닫기·영상 건너뛰기. M: 소리 끄기·켜기. 꼭 볼 영상 6편은 처음 한 번은 건너뛸 수 없다." width="100%">

> [!TIP]
> **축제 부스에서는** 인터넷이 불안하면 Windows ZIP을 미리 받아 두세요. 다음 사람 차례에는 새로고침하면 첫 맵부터 다시 시작합니다. 스피커는 ‘소리 들어 보기’에서 가장 작게 나오는 영상 소리가 잘 들리는 크기로 맞추고, 조용해야 하는 곳에서는 ‘소리 없이 하기’나 <kbd>M</kbd>을 씁니다.

<details>
<summary><b>🧰 문제가 생기면</b></summary>

| 이럴 때 | 이렇게 하세요 |
|---|---|
| 🔇 소리가 안 나요 | 첫 화면에서 **소리 들어 보기**를 누릅니다. 인터넷 창은 화면을 한 번 누르기 전에는 소리를 막습니다. <kbd>M</kbd>으로 꺼 두지 않았는지도 봅니다. |
| 🛡️ ‘Windows의 PC 보호’ 창이 떠요 | **추가 정보** → **실행**. 코드 서명이 없어서 나오는 안내입니다. |
| 📦 ‘게임을 열지 못했어요’가 나와요 | ZIP을 **모두 압축 풀기**로 푼 다음, 푼 폴더에서 다시 실행합니다. |
| 🌐 인터넷 창이 안 열려요 | 검은 창(또는 터미널)에 나온 주소를 인터넷 창에 직접 입력합니다. |
| 📄 파일을 두 번 눌러 열었더니 빈 화면이에요 | `index.html`을 바로 열면(file://) 동작하지 않습니다. exe, `START_XETOPIA.cmd`, `node game/server.mjs` 중 하나로 엽니다. |
| 🔁 처음부터 다시 하고 싶어요 | 새로고침합니다. 첫 맵부터 시작하고 영상 첫 시청 기록도 지워집니다. |
| ⏭️ 영상이 안 넘어가요 | 오프닝·맵 이동 3편·보스 입장·엔딩 6편은 처음 한 번은 끝까지 봅니다. |
| 📱 휴대폰에서 안 돼요 | 키보드와 마우스가 필요합니다. 컴퓨터에서 열어 주세요. |

</details>

---

## 만든 사람들

<img src=".github/readme/team.svg" alt="XETOPIA를 만든 사람들(가나다순): 고승한, 박주성, 박초이, 이소예, 인성빈, 채유연, 천강희. AI 에이전트 Claude, Codex와 함께 만들었다." width="100%">

## 만든 방식

**사람이 정하고, AI 에이전트가 만듭니다.** 팀이 방향과 결정을 맡고, **Claude**는 기획·설계·검수를, **Codex**는 구현·렌더·테스트를 맡았습니다. 작업마다 남긴 명세·승인·증거는 이 공개 저장소에 그대로 있습니다.

### 개발 방식

<img src=".github/readme/method.svg" alt="사람은 판단을, AI는 나머지를. 품질이 일등: 결과를 좌우하는 판단에 사람이 집중하고 나머지는 AI에게. 말로 길게 방향을 준다: 음성 입력을 AI가 요약해 문서로. 나란히 놓고 고른다: 원래·이전·이번을 같은 지점에서 비교. 직접 해 보고 들어 본다: AI의 검토는 승인이 아니다. 문제는 알아서, 결정은 물어서: 커밋·규칙 변경·비용·예술적 결정은 승인 뒤에만. 결정은 말한 그대로: 결정 원문과 취향을 한 곳에만 적는다." width="100%">

### AI 에이전트 설계

<img src=".github/readme/agent-design.svg" alt="AI 에이전트 설계: 제작팀, Master Claude, Codex 세 줄 사이를 여덟 단계가 오간다. 1 방향 말하기, 2 명세와 승인, 3 실행 전 검사, 4 구현·렌더·측정, 5 보고서·증거, 6 검수, 7 직접 확인, 8 배포. 직접 확인에서 고칠 점이 있으면 다시 명세로 돌아간다." width="100%">

<img src=".github/readme/rules.svg" alt="설계에서 지킨 여덟 가지. 1 실행 창구는 한 곳. 2 승인 범위는 해시로. 3 실행 전 13가지 검사. 4 한 번에 하나, 파일마다 담당 하나. 5 증거로 검수. 6 모델은 작업마다. 7 문서도 검사. 8 실수는 규칙으로." width="100%">

> [!NOTE]
> 공개 저장소라서 토큰·비밀번호·개인 경로는 커밋하지 않고, 파일은 이름으로만 골라 커밋합니다. 퍼즐 정답과 처음 판의 숫자는 문서·영상·기록 어디에도 적지 않습니다.

<details>
<summary><b>기록을 보는 곳 (2026-12-08 기준 숫자)</b></summary>

| 보고 싶은 것 | 위치 |
|---|---|
| 역할 정의 | [docs/roles/design.md](docs/roles/design.md), [docs/roles/engineering.md](docs/roles/engineering.md) |
| 운영 규칙, 실행 전 검사, 모델 정책(10절) | [docs/control/README.md](docs/control/README.md) |
| 작업 파일 84개(승인 원문·상태·로그) | `docs/control/tasks/` · 영상 V 31, 환경·도구 E 19, 소리 A 10, 통합·배포 I 9, 결정 D 8, 게임 G 7 |
| 명세와 보고서 / 검수 증거 | `docs/specs/` / `docs/evidence/` |
| 결정 원문, 작업 취향 35개 | [00_START_HERE.md](docs/design/00_START_HERE.md) 2절, [PREFERENCES.md](docs/design/PREFERENCES.md) |
| 교훈 20개 | [LESSONS.md](docs/control/LESSONS.md) |
| 문서 전체 안내 | [docs/INDEX.md](docs/INDEX.md) |

</details>

---

## 배포 이력

<img src=".github/readme/releases.svg" alt="네 번의 배포. v0.1.0(2026-12-04): 초판, 다섯 맵·세 퍼즐·보스·엔딩과 무음 오프닝. v0.2.0(2026-12-05): 셀 그림 영상 25편을 게임에 넣음. v0.3.0(2026-12-07): 영상 25편을 새 이야기·종이 화풍·새 소리로 바꿈. v0.3.1(2026-12-07, 최신): 시작 전 소리 확인 화면, 보상 소리를 영상 뒤로, 스도쿠 안내 말풍선 수정." width="100%">

<p align="center">릴리스 페이지 · <a href="https://github.com/fortis-lab/XETOPIA/releases/tag/v0.3.1"><b>v0.3.1</b></a> · <a href="https://github.com/fortis-lab/XETOPIA/releases/tag/v0.3.0">v0.3.0</a> · <a href="https://github.com/fortis-lab/XETOPIA/releases/tag/v0.2.0">v0.2.0</a> · <a href="https://github.com/fortis-lab/XETOPIA/releases/tag/v0.1.0">v0.1.0</a></p>

아직 확인하지 못한 것: 실제 부스 스피커로 들었을 때의 크기, 다른 PC, Safari와 휴대폰 브라우저.

## 만든 재료와 크레딧

| | |
|---|---|
| ⚙️ **엔진** | [Phaser](https://phaser.io/) 3.90.0(MIT), 효과 라이브러리 PixelFX(MIT, `third_party/pixelfx-5294518/`). 라이선스 원문은 배포판 웹 폴더의 credits 폴더에 있습니다. |
| 🎵 **소리** | 게임 소리 40개는 모두 CC0입니다([출처 목록](release/v0.3.1/web/credits/소리.txt)). 영상 소리도 CC0 음원과 직접 합성한 소리로 만들었습니다. 성우와 TTS(음성 합성)는 쓰지 않았습니다. |
| 🎨 **그림** | 제공받은 원본 맵을 바탕으로 이미지 생성 도구로 게임용 층을 만들었습니다(프롬프트와 원본 해시: `game/art/provenance.json`). 영상 그림은 이미지 생성과 Remotion 합성으로 만들었습니다. |
| 📄 **라이선스** | 아직 라이선스 파일이 없습니다. 게임 코드·그림·영상의 재사용 조건은 정해지지 않았고, 외부 자료는 각 자료의 라이선스를 따릅니다. |

---

## 개발자용 안내

현재 고정본·배포판·대본은 [docs/INDEX.md](docs/INDEX.md) 0절 ‘현재 기준’ 표 한 곳에만 적습니다. 공통 작업 규칙은 [AGENTS.md](AGENTS.md)에 있습니다. 실행만 하려면 위의 [소스에서 실행](#소스에서-실행)으로 충분합니다.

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
- 빌드 결과를 새 고정본으로 남기는 `npm --prefix game/world run checkpoint <id>`도 있습니다. 이 프로젝트에서는 새 고정본을 만들 때 승인을 따로 받습니다.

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
