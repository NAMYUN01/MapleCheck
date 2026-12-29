![MapleCheck · KRONOS & HYPERION · 한국어 / English](docs/MapleCheck-preview.png)

# 메이플 체크 · MapleCheck

[![Windows용 메이플 체크 다운로드 · Download MapleCheck for Windows](docs/download.svg)](https://github.com/NAMYUN01/MapleCheck/releases/download/v1.1.0/MapleCheck-1.1.0.exe)

[Windows 64비트 실행 파일 받기](https://github.com/NAMYUN01/MapleCheck/releases/download/v1.1.0/MapleCheck-1.1.0.exe)　·　[모든 버전 / All releases](https://github.com/NAMYUN01/MapleCheck/releases)

GMS Heroic의 캐릭터별 체크리스트, 보스 일정, 결정석 수입과 해방 예정일을 관리하는 Windows 위젯입니다.

A Windows desktop widget for GMS Heroic. Track daily tasks, plan boss runs and compare your crystal income with your weekly and monthly goals.

**KRONOS · HYPERION**　 / 　[한국어 사용법](docs/guide.md)　 / 　[English guide](docs/guide-en.md)　 / 　[Release notes](docs/release.md)

## 다운로드 · Download

[**MapleCheck-1.1.0.exe**](https://github.com/NAMYUN01/MapleCheck/releases/download/v1.1.0/MapleCheck-1.1.0.exe)　·　Windows 10 / 11 x64　·　.NET Framework 4.8　·　Microsoft Edge WebView2 Runtime

한국어와 영어를 한 파일에서 지원합니다. 처음에는 한국어로 열립니다. 상단 테마 버튼 왼쪽의 **ENG**를 눌러 영어로, **KOR**를 눌러 한국어로 바꿀 수 있습니다.

Click **ENG** just to the left of the theme button to switch to English. Click **KOR** to switch back. MapleCheck remembers your choice and shares the same records in both languages.

| 한국어 | English |
|:---:|:---:|
| [![한국어 화면](docs/screenshots/overview.png)](docs/screenshots/overview.png) | [![English dashboard](docs/screenshots/english.png)](docs/screenshots/english.png) |

예시 화면에는 가상 캐릭터를 사용했습니다. 처음 실행하면 빈 목록이 열립니다.  
Screenshots use fictional characters. Your first launch starts with an empty list.

## 캐릭터 조회 · Character lookup

1. **보스 체크리스트 → ＋ 캐릭터**에서 **크로노스(KRONOS)** 또는 **하이페리온(HYPERION)**을 선택하세요.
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

- 기록은 `%LOCALAPPDATA%\MapleCheck`에 저장됩니다. 업데이트 전에 **위젯 설정 → 백업 저장**을 권장합니다. 백업에는 캐릭터 정보와 참고 이미지가 포함됩니다.
- 닉네임을 직접 조회할 때만 넥슨 공개 랭킹에 검색 요청을 보냅니다. 보스 격파와 드랍템은 직접 체크합니다.
- Data stays on your computer. Keep your backup files private. Using **Look up** sends your character name to Nexon’s public rankings and requests an available profile image.
- MapleCheck is an unofficial companion tool. Crystal prices and liberation projections are estimates and may change with game updates.

