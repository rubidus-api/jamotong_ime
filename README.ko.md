**한국어** | [English](README.md) — **Jamotong v0.76.10** — [Pages](https://rubidus-api.github.io/jamotong_ime/) — [MSI](https://github.com/rubidus-api/jamotong_ime/releases/download/v0.76.10/jamotong-0.76.10.msi) · [ZIP](https://github.com/rubidus-api/jamotong_ime/releases/download/v0.76.10/jamotong-0.76.10.zip) · [Cleanup tool](https://github.com/rubidus-api/jamotong_ime/releases/download/v0.76.10/jamotong-cleanup-0.76.10.exe) · [Manual(en)](https://github.com/rubidus-api/jamotong_ime/releases/download/v0.76.10/jamotong-manual-0.76.10-en.pdf) · [Manual(ko)](https://github.com/rubidus-api/jamotong_ime/releases/download/v0.76.10/jamotong-manual-0.76.10-ko.pdf)

# Jamotong (자모통)

> [!IMPORTANT]
> **아카이브 및 리브랜딩 안내 — [RubraKey (루브라키)](https://github.com/rubidus-api/rubrakey)로 이동했습니다**
>
> 자모통(Jamotong)은 v0.76.10을 마지막으로 루브라(Rubra) 시리즈인 **루브라키(RubraKey)**로 리브랜딩되었으며, 이 저장소는 아카이브(읽기 전용) 처리됩니다.
>
> | 이동 안내 | 바로가기 |
> |---|---|
> | **루브라키 홈페이지 (GitHub Pages)** | **[→ 루브라키 홈페이지(Pages) 바로가기](https://rubidus-api.github.io/rubrakey/)** (`https://rubidus-api.github.io/rubrakey/`) |
> | **루브라키 GitHub 저장소** | **[→ 루브라키 GitHub 저장소 바로가기](https://github.com/rubidus-api/rubrakey)** · **[최신 릴리스](https://github.com/rubidus-api/rubrakey/releases)** |
> | **기존 자모통 완전 자동 삭제 도구 (v0.76.10)** | **[⬇ jamotong-cleanup-0.76.10.exe 다운로드 (홈페이지)](https://rubidus-api.github.io/jamotong_ime/downloads/jamotong-cleanup-0.76.10.exe)** · **[⬇ GitHub 릴리스 미러](https://github.com/rubidus-api/jamotong_ime/releases/download/v0.76.10/jamotong-cleanup-0.76.10.exe)** |
>
> 루브라키는 Windows 등록과 설정 경로(`%APPDATA%\RubraKey`)가 자모통과 독립적으로 분리되어 있습니다. 기존 자모통 사용자는 "설치된 앱"이나 **[jamotong-cleanup-0.76.10.exe](https://rubidus-api.github.io/jamotong_ime/downloads/jamotong-cleanup-0.76.10.exe)**로 자모통을 정리한 뒤 **[루브라키 홈페이지(Pages)](https://rubidus-api.github.io/rubrakey/)** 또는 **[루브라키 GitHub](https://github.com/rubidus-api/rubrakey)**로 옮겨 가시기 바랍니다.

**순수 C23 + WinAPI 로 만든 Windows 10·11 용 한글 입력기(IME)** — 프레임워크도 외부 라이브러리도 없는
TSF(Text Services Framework) 텍스트 서비스입니다. Windows 에서 한글을 치면서 작고, 인터넷 없이 돌고,
자판을 텍스트 파일로 직접 만들 수 있는 입력기를 찾는 분을 위한 것입니다.

## 장점

- 의존성이 없습니다. 프레임워크·런타임·외부 라이브러리 없이 C 와 Win32 API 만 쓰며, 정적 링크한
  DLL 두 개(64/32비트)와 데이터 파일이 전부입니다. Windows 10 이상에서 동작합니다.
- 호스트마다 입력 경로를 실행 중에 스스로 고릅니다. 표준 TSF 문서에서는 문서 안 밑줄 조합,
  레거시(CUAS)·단명 문서에서는 커밋 전용 + 떠 있는 미리보기입니다. 판단 기준은 앱 이름이 아니라
  호스트가 알리는 문서 상태 플래그입니다. 메모장·AkelPad·PuTTY·카카오톡·Edge 등에서 실기로 확인했습니다.
- 무간섭(직접 입력) 모드가 있습니다. 켜면 키를 하나도 가로채지 않아, 원격 데스크톱 너머의
  원격 PC IME 로 한글을 입력할 수 있습니다. 트레이 메뉴나 단축키로 켜고 끕니다.
- 자판이 데이터입니다. 두벌식·세벌식 내장 외에 평문 `.jmt` 파일로 정적 리맵·한글 조합
  자판·모아치기(조합) 자판을 정의할 수 있고, 설정을 내보낸 파일 하나로 다른 PC 에 그대로 옮겨집니다.
- 한자 변환 데이터가 실용 규모입니다. 고유 한자 9,525자(인명용 표준 100%)·복합어 약
  2,200개·훈음 6,832자를 오프라인 파일로 담았습니다.
- 설치·제거·업그레이드에 로그아웃이 필요 없습니다.
- MIT 라이선스이고, 구현 과정 전체가 공개 매뉴얼(`winapi-c-ime-manual.ko.md`)로 남아 있습니다.

## 다운로드

> [!WARNING]
> **새 설치와 업데이트는 루브라키(RubraKey)로 이동했습니다:** **[루브라키 홈페이지(Pages)](https://rubidus-api.github.io/rubrakey/)**, **[루브라키 GitHub](https://github.com/rubidus-api/rubrakey)**, 또는 **[루브라키 릴리스](https://github.com/rubidus-api/rubrakey/releases)**를 이용해 주세요.
> 기존 자모통 사용자는 먼저 **[⬇ jamotong-cleanup-0.76.10.exe (홈페이지 직접 다운로드)](https://rubidus-api.github.io/jamotong_ime/downloads/jamotong-cleanup-0.76.10.exe)** (미러: **[GitHub 릴리스](https://github.com/rubidus-api/jamotong_ime/releases/download/v0.76.10/jamotong-cleanup-0.76.10.exe)**)로 기존 판을 모두 자동 삭제한 뒤 옮겨 가시기 바랍니다. 아래 표의 자모통 패키지는 아카이브된 마지막 판(v0.76.10)입니다.

| | 아카이브된 v0.76.10 릴리스 및 삭제 도구 |
|---|---|
| **⬇ 기존 자모통 완전 자동 삭제 도구 (기존 사용자 권장)** | **[jamotong-cleanup-0.76.10.exe (홈페이지)](https://rubidus-api.github.io/jamotong_ime/downloads/jamotong-cleanup-0.76.10.exe)** · **[GitHub 릴리스](https://github.com/rubidus-api/jamotong_ime/releases/download/v0.76.10/jamotong-cleanup-0.76.10.exe)** — 이 PC 에서 자모통의 **모든 판**을 지웁니다: 설치본, 예전 언어 팩, 설치기 없이 한 등록(zip), 옛 IMM32 입력기와 그것들이 남긴 것. 내 설정은 칸을 체크할 때만. zip 을 푼 폴더에서는 `jamotong*` 파일을 지우고, README·LICENSE 같은 흔한 이름은 폴더 이름이 `Jamotong` 또는 `jamotong-<판>` 이고 그 안에 프로그램이 있을 때만 지웁니다(`jamotong_ime` 같은 소스 폴더 등은 그대로 두고 기록합니다). 실행 → 관리자 확인 → 모두 지우기; 재부팅하라고 하면 재부팅한 뒤 다시 실행하세요 |
| 자모통 설치 패키지 (아카이브) | [jamotong-0.76.10.msi](https://github.com/rubidus-api/jamotong_ime/releases/download/v0.76.10/jamotong-0.76.10.msi) — 두 번 눌러 설치(영어·한국어, 폴더 선택). **파일 하나**: 구성 요소 페이지에서 중국어 간체·번체·일본어를 체크하면 함께 설치됩니다(셋 다 약 21MB). 제거는 "설치된 앱"에서 |
| 자모통 zip (설치기 없음) | [jamotong-0.76.10.zip](https://github.com/rubidus-api/jamotong_ime/releases/download/v0.76.10/jamotong-0.76.10.zip) — 같은 파일만 담았습니다. 손으로 두고 등록합니다([설치와 제거](https://rubidus-api.github.io/jamotong_ime/ko/manual/manual-01-install.html) 참고) |
| 입력기 목록 복구 도구 | [jamotong-ime-list-repair-0.18.0.zip](https://github.com/rubidus-api/jamotong_ime/releases/download/v0.18.0/jamotong-ime-list-repair-0.18.0.zip) — Win+Space 에 설치 안 한 IME 가 잔뜩 보일 때 (README 동봉) |

전체 버전 목록·릴리스 노트: [Releases](https://github.com/rubidus-api/jamotong_ime/releases)

MSI 를 두 번 누르면 관리자 권한을 한 번 묻고(입력기는 기계 전체에 등록합니다) `C:\Program Files\Jamotong`
또는 고른 폴더에 설치합니다. 재부팅을 강요하지 않습니다. 그다음 `Win+Space` 에서 **Jamotong IME** 를 고르세요.
조용한 설치, zip, 업그레이드, 설치 폴더 규칙, 제거는 [설치와 제거](https://rubidus-api.github.io/jamotong_ime/ko/manual/manual-01-install.html)에 있습니다.
설치기 없이(zip) 쓸 때는 파일을 `C:\Program Files\Jamotong` 처럼 관리자만 바꿀 수 있는 폴더에 복사하고, 그 폴더에서
관리자 명령 프롬프트로 `jamotong.exe --register` 를 실행하세요. `jamotong.exe --unregister` 로 다시 뺍니다.

## 빠른 사용

1. `Win+Space` → **Jamotong IME**. 첫 자판은 영어 QWERTY 이고, **한/영 키**(오른쪽 Alt, Shift+Space 도)를
   누르면 한글 두벌식으로 바뀝니다.
2. `gks` 를 치면 `한` 이 나옵니다. 조합 중인 음절은 글 안에 밑줄로, 필요한 앱에서는 캐럿 옆 작은 칩으로
   보입니다. 백스페이스는 자모 하나씩 지웁니다.
3. 조합한 음절(또는 고른 글)에서 **한자 키**를 누르면 한자 후보가 뜹니다.

| 기능 | 기본 단축키 |
|---|---|
| 자판 전환(한/영) | 한/영 키, 오른쪽 Alt, Shift+Space |
| 한자 / 특수문자 | 한자 키 |
| 유니코드 직접 입력 | Ctrl+Alt+U |
| 설정 창 열기 | Ctrl+Alt+K |
| 무간섭(직접 입력) 모드 켜기/끄기 | Ctrl+Alt+P (트레이 아이콘 우클릭 메뉴에서도) |

일상 사용, 원격 데스크톱, 설정 파일과 모든 선택 사항은 [기본 사용법](https://rubidus-api.github.io/jamotong_ime/ko/manual/manual-02-everyday-use.html)에 있습니다.

## 특징

- **문서마다 고르는 두 입력 경로**: 표준 TSF 문서는 글 안에서 밑줄로 조합합니다. 레거시(CUAS·IMM32 브리지)와
  단명 문서(크롬·엣지 포함)는 완성된 음절만 넣고, 조합 중인 음절은 캐럿 옆 떠 있는 칩에 보여 줍니다(글꼴·크기 설정
  가능). 다른 곳을 누르면 칩의 음절은 친 자리에 확정됩니다.
- **자판**: 두벌식·세벌식(최종) 내장, `.jmt` 파일로 사용자 자판 추가 — 정적 리맵/한글 조합
  자판/모아치기 자판(레이어·탭-홀드·마우스 동작, [사용자 자판](https://rubidus-api.github.io/jamotong_ime/ko/manual/manual-03-layouts.html) 참고).
- **한자 변환**: 조합 중 음절 + 한자 키 → 후보 창(훈음 표시; 훈음이 없는 한자는 음만 보이고
  `U+XXXX` 로 떨어지지 않습니다) — 또는 **글을 블록으로 고르고 한자 키**(레거시 앱에서도 됩니다).
  독음 자료 = 고유 한자 약 9,525자(Unicode Unihan + 대법원 인명용 한자, 인명용 표준 한자
  100%, 교육용 기초 한자 우선 정렬) + 단어 약 2,200개 + 훈음 1,784자.
- **특수문자**: 자음 + 한자 키 (ㅁ=기호, ㅅ=그리스 문자, ㅈ=로마 숫자 등 관례).
- **유니코드 직접 입력**: `Ctrl+Alt+U` → 16진 코드 포인트(실시간 미리보기 + 문자 이름 —
  한자면 훈음/음, 그 밖은 유니코드 블록 이름) → Enter.
- **단축키 전면 사용자화**: 모든 기능(자판 전환·한자·유니코드 입력·설정 열기·무간섭 모드)에
  **단축키를 여러 개**(기능마다 8개까지) 둘 수 있습니다.
- **무간섭(직접 입력) 모드**: 원격 데스크톱 등에서 자모통이 키를 하나도 가로채지 않게 하는
  토글(`Ctrl+Alt+P`, 또는 트레이 아이콘 우클릭 메뉴)입니다. 켜져 있는 동안 아이콘이 회색 줄표로 바뀌고,
  자판 전환 키까지 원격으로 그대로 가서 원격 PC 의 IME 로 한글을 입력할 수 있습니다.
- **관리 앱**(`jamotong.exe`): 트레이 상주가 아니라 작업 표시줄·작업 관리자에 나오는 일반 앱입니다.
  `.jmt` 자판 파일 열기/편집/검증, TSF 없이 입력 시험, 설정 창 열기를 한곳에서 합니다.
- 32/64비트 앱 모두 지원(각각의 DLL), Win11 입력 표시기 브랜딩 아이콘.

## 배경

크롬 원격 데스크톱에서 오른쪽 Shift 가 한글 입력기와 함께 제대로 동작하지 않은 것이 시작이었습니다. 우회하는 대신
최신 방식인 TSF 로 입력기를 직접 만들기로 했지만, 구버전 IME(IMM32)와 그 호환 계층, TSF, 새 UI 의 앱이 서로 엇갈려
모든 앱에서 올바로 동작하는 IME 는 생각보다 어려웠습니다. 목표는 아직 진행 중입니다. 자세한 이야기는
[사용 설명서 사이트](https://rubidus-api.github.io/jamotong_ime/ko/)에 있습니다.

## 상태

- **v0.76.10 으로 아카이브되었습니다.** 이후 개발은 **[RubraKey (루브라키)](https://github.com/rubidus-api/rubrakey)**에서 이어집니다. 자모통의 모든 판은 [Releases](https://github.com/rubidus-api/jamotong_ime/releases)와
  [CHANGELOG.md](CHANGELOG.md)에 있습니다.
- Windows 11(x64)의 메모장, Edge, AkelPad, Notepad++, PuTTY, 콘솔, 카카오톡, WinForms 입력칸, 설정, 작업 표시줄
  검색에서 확인했습니다. 크롬은 Edge 와 같은 엔진을 쓰며 따로 시험하지 않았습니다.
- 확인하지 못한 것: 화면 읽기 프로그램, 125/150 % 배율의 트레이, Windows 10 실기, 코드 서명판(릴리스 파일은
  **아직 코드 서명이 없어** 처음 실행할 때 SmartScreen 경고가 나올 수 있습니다).

## 문서

- **[사용 설명서](https://rubidus-api.github.io/jamotong_ime/ko/)** — 설치와 제거, 기본 사용법, 설정, 내 `.jmt` 자판 만들기
  ([English](https://rubidus-api.github.io/jamotong_ime/en/)). 판마다 PDF 를 릴리스에 붙입니다.
- **[`jmt-format.ko.md`](jmt-format.ko.md)** — `.jmt` 자판 형식 전체 참조 ([English](jmt-format.md)).
- **[`winapi-c-ime-manual.ko.md`](winapi-c-ime-manual.ko.md)** — WinAPI 와 C 만으로 IME 를 만드는 종합 매뉴얼
  (COM 기초부터, 시행착오와 결론 포함; [English](winapi-c-ime-manual.md)).
- **`examples/minimal-tip/`** — 동작하는 최소 TSF IME 예제(약 200줄). 처음 IME 를 만드는 분을 위한 것이며,
  개발자 매뉴얼 §0.5 가 안내합니다.
- [CHANGELOG.md](CHANGELOG.md) — 버전별 변경 이력.

**확장 정책**: 사용자 자판은 코드 없는 `.jmt` 데이터 형식으로 정의합니다 — 자판이 네이티브 코드를 실행하지
않습니다. `src/jamotong_plugin.h`의 DLL 플러그인 인터페이스는 **실험적이고 꺼져 있습니다**(자동으로 불러오지
않음). TIP 는 모든 호스트 프로세스에 올라가므로 거기서 남의 코드를 실행하는 것은 안전하지 않습니다.

## 빌드

MinGW-w64 크로스 컴파일 (Linux에서):

```sh
make            # dist/jamotong.dll (x64)
make win32      # dist/jamotong32.dll (x86)
make configapp  # dist/jamotong.exe (관리 앱: .jmt 편집/설정/입력 테스트)
make stage      # 위 전부 빌드 + redist/(한자 데이터·자판) 를 dist/에 복사
                #  → dist/ 가 설치할 파일 (설치 절의 --register 참고)
```

`redist/`에는 실행에 필요한 재배포 데이터가 있습니다: 한자 독음 테이블(`hanja.txt`),
훈음 표(`hanja_hunum.txt`), Unicode License 사본, 예제·배포 자판(`.jmt`).

## 라이선스

코드: [MIT License](LICENSE). 한자 독음 데이터는 Unicode Unihan DB(Unicode License v3, 배포 zip에
고지 동봉), 대법원 인명용 한자 공공데이터(rutopio/Korean-Name-Hanja-Charset, MIT), 단어 매핑
(jemdiggity/hanja-wordlist, MIT; 한글↔한자 매핑만, 뜻풀이 제외)에서 파생했습니다. 트레이·언어바·프로필 아이콘의 글자는 이 프로젝트가 직접 그린 점 글꼴(MIT, `src/icon_font8.h`)입니다. 0.76.0 까지 프로필 아이콘이 쓰던
비트맵 글꼴 [Spleen 5x8](https://github.com/fcambus/spleen)
(Copyright (c) 2018-2026, Frederic Cambus; **BSD 2-Clause License**) 파생 글리프 파일 `src/icon_font.h` 는 소스에 남아 있고(0.76.1 부터 어떤 아이콘도 쓰지 않음), 고지는 `src/icon_font.h`와 [COPYRIGHT.md](COPYRIGHT.md)(배포 zip에도 동봉)에 있습니다. GPL/LGPL/CC BY-SA
자료는 쓰지 않습니다.
