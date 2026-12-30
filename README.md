![MapleCheck · KRONOS & HYPERION · 한국어 / English](docs/MapleCheck-preview.png)

# 메이플 체크 · MapleCheck

[![웹에서 바로 실행 · Open MapleCheck in your browser](docs/web.svg)](https://namyun01.github.io/MapleCheck/) [![Windows용 메이플 체크 다운로드 · Download MapleCheck for Windows](docs/download.svg)](https://github.com/NAMYUN01/MapleCheck/releases/download/v1.1.0/MapleCheck-1.1.0.exe)

**웹사이트 / Website**　<https://namyun01.github.io/MapleCheck/>

GMS 히로익에서 캐릭터별 숙제, 보스 일정, 결정석 수입과 해방 예정일을 관리하세요. 웹 버전은 설치나 로그인 없이 바로 사용할 수 있습니다.

Track daily and weekly tasks, boss runs, crystal income and liberation dates for your GMS Heroic characters. Open the web app without installing anything or signing in.

[**서버 등록 / World setup**](#world-setup) · [한국어 사용법](docs/guide.md) · [English guide](docs/guide-en.md) · [Release notes](docs/release.md) · [All releases](https://github.com/NAMYUN01/MapleCheck/releases)

## 시작하기 · Getting started

- **Web**　[브라우저에서 실행 / Open in browser](https://namyun01.github.io/MapleCheck/) · KRONOS & HYPERION
- **Windows**　[**MapleCheck-1.1.0.exe**](https://github.com/NAMYUN01/MapleCheck/releases/download/v1.1.0/MapleCheck-1.1.0.exe)　·　Windows 10 / 11 x64　·　.NET Framework 4.8　·　Microsoft Edge WebView2 Runtime

오른쪽 위 테마 버튼 왼쪽의 **ENG**를 누르면 영어로, **KOR**를 누르면 한국어로 전환됩니다.<br>
Use **ENG** or **KOR** beside the theme button to switch languages. Both languages share the same records.

| 한국어 | English |
|:---:|:---:|
| [![한국어 화면](docs/screenshots/overview.png)](docs/screenshots/overview.png) | [![English dashboard](docs/screenshots/english.png)](docs/screenshots/english.png) |

예시 화면에는 가상 캐릭터를 사용했습니다. 처음 실행하면 빈 목록이 열립니다.<br>
Screenshots use fictional characters. Your first launch starts with an empty list.

<a name="world-setup"></a>

## 서버 등록 · World setup

**크로노스**(KRONOS)와 **하이페리온**(HYPERION)은 기본 서버입니다. 별도 설정 없이 닉네임으로 캐릭터를 조회할 수 있습니다.<br>
**KRONOS and HYPERION** support character lookup by name without any setup.

### 챌린저스·관아 추가 · Challengers and Quanna

**1.** 오른쪽 위 **전체 서버** 옆의 설정 버튼을 누르고 **기간제 서버 설정**을 펼치세요.<br>
Click the **World settings** button beside **All worlds** in the top right, then expand **Event worlds**.

[![전체 서버 오른쪽의 서버 설정 버튼 · World settings button beside All worlds](docs/screenshots/world-settings.jpg)](docs/screenshots/world-settings.jpg)

**2.** 원하는 서버의 **사용**을 체크하고 **GMS 기준**으로 시작일과 종료일을 입력한 뒤 **적용**을 누르세요. 종료일 당일까지 사용할 수 있습니다.<br>
Check **Enabled** for the world you want, enter the start and end dates in **GMS time**, then click **Apply**. The end date is included.

[![챌린저스와 관아의 사용 체크박스, 시작일, 종료일 및 적용 버튼 · Event world dates and Apply button](docs/screenshots/event-worlds.jpg)](docs/screenshots/event-worlds.jpg)

**3.** 운영 기간 중 **보스 체크리스트 → ＋ 캐릭터**에서 해당 서버를 선택하고 캐릭터 정보를 직접 입력하세요. **관아는 수입 집계에서 제외됩니다.**<br>
While the world is active, choose it in **Boss Checklist → + Character** and enter your character details manually. **Quanna is excluded from income totals.**

## 캐릭터 조회 · Character lookup

1. **보스 체크리스트 → ＋ 캐릭터**에서 **크로노스** 또는 **하이페리온**을 선택하세요.
2. 닉네임을 입력하고 **조회** 또는 **Enter**를 누르세요. 공개 랭킹에서 일치하는 캐릭터의 레벨, 직업과 프로필 이미지를 가져옵니다. 조회가 되지 않으면 직접 입력할 수도 있습니다.
3. **추가 후 보스 설정**에서 난이도와 파티 인원을 선택하세요. 상단 서버 목록으로 서버별 내역과 전체 합계를 전환합니다.

Open **Boss Checklist → + Character**, choose your world, enter your character name and press **Enter** or **Look up**. Check the returned profile, then select **Add and set bosses**. Manual entry works offline.

[HYPERION 조회 화면 · Lookup example](docs/screenshots/lookup.png)　 / 　[라이트 모드 · Light mode](docs/screenshots/light.png)

## 수입과 해방 · Income and liberation

주간 예상액은 보라색, 월간 예상액은 청록색입니다. **월간 예상 수입**에서 캐릭터별 예상액과 실제 수입을 비교하세요. **누적 현황**에서는 기간과 서버를 선택해 수입과 드랍템을 볼 수 있습니다.

Choose a weekday or use the boss calendar to assign weekly income to a month. Open **History** to review clears and drops by world. Weekly estimates are purple and monthly estimates are teal.

| 월간 수입 · Monthly income | 최근 4주 · Last four weeks |
|:---:|:---:|
| [![월간 수입](docs/screenshots/income.png)](docs/screenshots/income.png) | [![수입 그래프와 드랍템](docs/screenshots/history.png)](docs/screenshots/history.png) |

**보스 스케줄** 아래의 해방 계산기에서 제네시스, 데스티니, 아스트라 목표를 설정하세요. **캘린더에 적용**을 누를 때만 해방 예정일이 달력에 반영됩니다.

Use the **Liberation Calculator** below the boss schedule to plan Genesis, Destiny or [Astra](docs/screenshots/liberation.png). Apply a date to the calendar when you are ready. Recalculating keeps the pinned date until you apply again.

| 데스티니 · Destiny | 캘린더 · Calendar |
|:---:|:---:|
| [![데스티니 해방 계산](docs/screenshots/destiny.png)](docs/screenshots/destiny.png) | [![보스 일정과 예상 해방일](docs/screenshots/calendar.png)](docs/screenshots/calendar.png) |

## 저장과 개인정보 · Data and privacy

- **웹** 기록은 현재 브라우저에 저장됩니다. 기기나 브라우저를 바꾸거나 사이트 데이터를 삭제하기 전에 **설정 → 백업 저장**으로 JSON 파일을 보관하세요.
- **Windows** 기록은 `%LOCALAPPDATA%\MapleCheck`에 저장됩니다. **위젯 설정 → 백업 저장**으로 백업할 수 있습니다.
- **기록 이전**　[이전 웹사이트](https://maplecheck-heroic.qwerty14725891.chatgpt.site/)나 Windows 앱에서 백업한 JSON 파일을 새 웹사이트의 **설정 → 백업 복원**에서 불러오세요. 복원하면 현재 기록과 설정이 백업 내용으로 교체됩니다.
- **개인정보**　캐릭터를 조회할 때만 서버와 닉네임으로 넥슨 공개 랭킹을 검색합니다. 웹 버전은 MapleCheck 조회 서버를 거칩니다. 보스 격파와 드랍템은 직접 기록합니다.

Web records stay in the current browser. The Windows app stores its own data locally. To move records, use **Export backup** on the [original site](https://maplecheck-heroic.qwerty14725891.chatgpt.site/) or in the Windows app, then choose **Settings → Restore backup** on the new site. Restoring replaces your current data and settings. Keep the JSON file private.

Only character lookups send a world and nickname to Nexon’s public rankings. The web app routes these requests through the MapleCheck lookup server.

MapleCheck is an unofficial companion tool. Crystal prices and liberation projections are estimates and may change with game updates.
