<p align="center">
  <img src="./assets/readme/hero-ko.svg" width="100%" alt="RefKey: 일반 키보드를 아티스트용 왼손 단축키 패드로, 모든 단축키를 해당 키캡 위에 표시">
</p>

<p align="center">
  <a href="#설치"><img src="https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078D4.svg" alt="Platform: Windows 10/11 x64"></a>
  <a href="#설치"><img src="https://img.shields.io/badge/platform-macOS%20Universal-000000.svg" alt="Platform: macOS Universal"></a>
  <a href="https://github.com/CTfish0101/RefKey-readme/releases"><img src="https://img.shields.io/badge/version-0.2.2-informational.svg" alt="Version"></a>
</p>

<p align="center">
  <a href="./README.md">简体中文</a> | <a href="./README.zh-TW.md">繁體中文</a> | <a href="./README.en.md">English</a> | <a href="./README.ja.md">日本語</a> | <strong>한국어</strong>
</p>

<p align="center">
  <a href="assets/screenshots/main.png"><img src="assets/screenshots/main.png" alt="RefKey 메인 창: 왼쪽 장면 및 펌웨어 목록, 가운데 시각적 키맵, 오른쪽 선택한 키의 동작 편집 패널" width="100%"></a>
</p>
<p align="center"><sub>시각적 키맵에서 키를 클릭해 바로 동작을 설정할 수 있으며, 모든 단축키가 해당 키캡 위에 표시됩니다. 입력 키를 누르면 언제든 일반 타이핑으로 돌아갈 수 있습니다.</sub></p>

## 왜 만들었나요

별도의 왼손 단축키 패드를 새로 구매하거나 낯선 하드웨어와 드라이버에 적응할 필요가 없습니다. RefKey는 사용 중인 일반 키보드와 게임패드를 왼손 단축키 패드로 바꿔 주며, 시각적 키맵에서 키를 클릭해 설정하면 모든 단축키가 해당 키캡 위에 그대로 표시됩니다.

내부 키 리매핑은 앱에 내장된 자체 개발 Rust 엔진이 직접 처리합니다. 별도의 외부 리매핑 프로세스나 가상 게임패드 드라이버가 필요 없으며 설정 파일을 직접 작성할 필요도 없습니다.

- **지원 플랫폼**: Windows 10 / 11 x64, macOS (Apple Silicon 및 Intel 유니버설)
- **기술 스택**: Tauri 2 + React 19 + TypeScript + Rust
- **프라이버시**: 100% 로컬 실행, 완전 오프라인 동작, 데이터 수집·업로드 없음
- **기능 범위**: 단축키 리매핑과 시각적 설정에 집중 (매크로 녹화 및 마우스 제스처 미지원)

## 주요 기능

<p align="center">
  <img src="./assets/readme/capabilities-ko.svg" width="100%" alt="RefKey 주요 기능: 시각적 키 매핑, 장면 자동 전환, 키당 4가지 동작, 단축키 가져오기, 게임패드 지원, IME 충돌 방지">
</p>

**시각적 키 매핑과 장면 관리**

- 하나의 물리 키에 **한 번 누르기**(탭 또는 유지), **두 번 누르기**(또는 **뗄 때 전송 on-release**), **길게 누르기**, **조합 키(Chord)** 총 4가지 독립 동작을 지정 가능
- 직관적인 WYSIWYG 키맵 및 동작 편집 패널: 키캡 중앙에 한 번 누르기와 길게 누르기를 나란히 표시하고, 왼쪽 하단에 두 번 누르기 / 뗄 때 전송을, 오른쪽 상단에 16색 배지로 조합 키(Chord)를 표시합니다. 원하는 키를 클릭해 오른쪽에서 바로 수정하고 8가지 키캡 색상으로 구분 가능
- **펌웨어 레이어**와 **앱 장면**을 명확히 분리: 메인 화면의 **펌웨어** 뷰에서 물리 키·노브·휠·스틱을 등록할 수 있으며, **KeyPeek(0xFF60 Raw HID)**을 통해 물리 키보드의 현재 펌웨어 레이어 상태를 실시간 추적
- 활성 창에 따라 해당 앱의 단축키 장면으로 자동 전환하며, 일치하는 앱이 없으면 전역 장면으로 폴백합니다. 각 장면은 Fn 하위 레이어를 지원하고 상단 바에서 여러 키보드 프리셋을 즉시 전환할 수 있습니다. 30%–100% 표준 배열, 분할 배열(왼손/오른손/양손 뷰) 및 기타 배열을 기본 제공하며 레이아웃 편집기에서 키 위치를 미세 조정해 사용자 지정 배열로 저장 가능
- 작업 중 현재 레이어와 IME 상태를 참고할 수 있는 클릭 통과형 읽기 전용 **오버레이 HUD** 제공 (배율, 투명도, 화면 위치, 표시 방식 조절 가능)

**단축키 가져오기 및 텍스트 파싱**

- PC에 설치된 크리에이티브 앱의 로컬 단축키 설정을 자동 스캔하고, 읽지 못할 경우 공식 기본값으로 폴백: **Clip Studio Paint**, **UDM(优动漫)**, **Photoshop**, **Illustrator**, **InDesign**, **After Effects**, **SAI**, **Huashijie Pro(画世界 Pro)**, **Krita**, **Affinity(`.afshort`)**
- 공식 기본 단축키 표 기본 내장: **Premiere Pro**, **Blender**, **3ds Max**, **Rhino**
- 이미지 형태의 단축키 표는 OCR로 추출한 텍스트를 그대로 붙여 넣으면 구조화된 키 매핑으로 자동 변환
- **QMK**(`info.json` + `keymap.c`), **Vial**(`.vil`), **ZMK**(`.keymap` / `.dtsi`) 키보드 펌웨어 설정 가져오기를 지원하며, 추가 레이어를 장면 하위 레이어로 매핑 가능

**게임패드 지원**

- Xbox 컨트롤러를 기본 지원하며, 내장 HID 호환 레이어를 통해 별도 프로그램 없이 **PS5 DualSense**, **Switch Pro**, **Joy-Con**(단독 또는 양손 결합 뷰)을 직접 연결 가능
- A/B/X/Y, 십자키, 스틱 방향, 숄더 버튼, 트리거 모두 매핑 가능하며, 스틱을 밀면 현재 Fn 레이어에 연동된 8방향 링이 펼쳐짐
- 듀얼 스틱 4/8방향 모드, 십자키 반대축 상쇄, 스틱/트리거 입력 깊이, 패들 키코드 조절 가능. 게임패드 연결·해제 시 메인 캔버스가 키보드와 게임패드 뷰 사이를 자동 전환
- 한 번 누르기, 길게 누르기, 조합 키별로 독립적인 진동 피드백 설정 가능(Switch HD 럼블 및 DualSense 물리 진동 미세 조정 지원) 및 Switch 플레이어 LED 표시 지원

**IME 충돌 방지(IME 가드)**

- 오직 **장면 + 입력 키** 상태만으로 IME를 제어합니다. 매핑된 장면이 활성화되면 영문 입력으로 자동 고정하고, 입력 레이어로 전환하거나 매핑을 일시 정지·엔진을 중지하면 기존 IME(중국어·일본어 등 지원)로 복원합니다. 전역 장면의 제어 여부는 별도 설정 가능

## 동작 방식

RefKey는 시각적 설정 UI와 자체 개발 키 매핑 엔진을 하나의 앱으로 통합했습니다. 현재 활성 창에 맞춰 단축키 장면을 자동 전환하고, 키보드와 게임패드 입력을 한 번 누르기·두 번 누르기·길게 누르기·뗄 때 전송·조합 키로 매핑하며 IME 상태도 함께 연동합니다.

## 설치

[Releases](https://github.com/CTfish0101/RefKey-readme/releases)에서 사용 중인 플랫폼에 맞는 설치 파일을 내려받으세요.

**Windows (`RefKey_0.2.2_x64-setup.exe`)**

- 기본 설치 경로는 `%ProgramFiles%\RefKey`입니다. 관리자 권한으로 실행되는 크리에이티브 앱에서도 키 입력이 정상 동작하고 업데이트·제거 시 앱을 깔끔하게 종료할 수 있도록 설치와 실행 모두 **관리자 권한이 필요**합니다.
- 서드파티 가상 드라이버에 의존하지 않으며 설치하지도 않습니다. 구버전에서 업그레이드하는 경우 앱 내에 구버전 잔여 파일 정리 및 ViGEmBus 선택적 제거 항목이 제공됩니다.
- 제거는 Windows **설정 → 앱**에서 진행하면 앱 종료와 자동 실행 작업 정리가 함께 이루어집니다.

> 키보드 입력 감지에 Windows 저수준 훅을 사용하므로 일부 보안 프로그램이 차단할 수 있습니다. 키 입력이 반응하지 않으면 RefKey를 백신 예외(화이트리스트)에 추가해 주세요.

**macOS (`RefKey_0.2.2_universal.dmg`)**

- Apple Silicon과 Intel Mac을 모두 지원하는 유니버설 빌드입니다. `.dmg`를 열어 RefKey를 **응용 프로그램(Applications)** 폴더로 드래그하세요.
- 처음 실행할 때 **시스템 설정 → 개인정보 보호 및 보안**에서 **손쉬운 사용** 및 **입력 모니터링** 권한을 허용해 주세요. 서명되지 않은 앱 경고가 표시되면 **개인정보 보호 및 보안**에서 **확인 없이 열기**를 선택하면 됩니다.

## 면책 조항

RefKey는 개인 프로젝트이며 Adobe, CELSYS, Autodesk, Maxon, Rhino, Microsoft, Sony, Nintendo 등 어느 기업과도 제휴하거나 공식 후원 관계가 없습니다.
본문에 언급된 소프트웨어 이름 및 상표는 호환성 설명을 위해서만 사용되었으며 각 권리자에게 귀속됩니다.
