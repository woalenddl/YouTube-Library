Morphe Manager → 패치 소스 → 원격 소스에 `https://github.com/woalenddl/YouTube-Library`를 등록하세요. 기존 로컬 Library 번들은 중복 선택하지 마세요.

# YouTube Library Native v0.8.0 (unofficial)

원본 YouTube 21.35.448 (versionCode 1561295329, API 29 이상)과 Morphe 2.8.0 전용 통합 프로필. 기존 YouTube의 동작과 화면을 재사용합니다.

## v0.8.0 변경 사항

번들 이름을 YouTube Library로 고정하고 별도의 버전 번호를 사용합니다. Morphe 2.8.0 기반 비공식 수정판입니다. 공식 번들과 중복 선택하지 마세요.

홈 화면 위젯은 가운데 재생 버튼을 넓히고, 사용 가능한 이전·다음 버튼과 재생 상태, 경과 시간을 표시합니다. 영상 제목과 검색어는 표시하지 않습니다. 1배속 외에는 재생 상태가 갱신될 때 시간을 업데이트합니다. 활성 세션이 없으면 가운데 버튼으로 앱을 엽니다.

## v0.8.0 동작 확인

1. 검색 한 번 → 시크릿 표시와 검색창이 열리는지 확인합니다. 검색 기록 보호는 실제 계정 기록으로 별도 확인해야 합니다.
2. 시크릿에서 내 탭 한 번 → 종료 및 재생목록 복귀. 다시 시크릿에 진입하고 계정 메뉴에서 직접 종료해도 같은지 확인합니다.
3. 일반 저장 목록 A에서 섞기를 켜고 B로 이동한 뒤 A를 다시 엽니다. 재시작과 섞기 끄기도 같은 방법으로 확인합니다.
4. 저장 목록 영상 재생 시 영상 아래에 순정 목록 패널을 자동으로 열고 다음 영상에서 다시 요청합니다. 닫기와 댓글 등 다른 패널 조작은 유지합니다. 추천 영역 삭제나 패널 강제 잠금은 없습니다. PiP, 백그라운드, 시크릿은 자동 열기 대상에서 제외합니다.

## Manager에서 사용

1. 이전 Library 번들 대신 v0.8.0 통합 MPP를 등록합니다. 다른 공식 번들과 중복 적용하지 않습니다.
2. 제공한 원본 21.35.448 APK를 선택합니다. 기존 패치 APK에 덧씌우지 않습니다.
3. 'YouTube Library native'를 활성화합니다(기본 활성화). 'Custom branding' 이름은 YouTube Library, Clone app의 패키지는 app.morphe.android.youtube.drive입니다. 공식 MicroG support는 필수 의존성입니다.
4. 이전 Library와 같은 서명이면 덮어쓰기 설치가 가능합니다. 일반 Morphe는 그대로 유지합니다.
5. 앱 실행 후 기존 MicroG 계정으로 사용합니다. 계정 전환 및 시크릿 모드 종료 등은 내 탭을 길게 눌러 기존 YouTube 계정 메뉴에서 할 수 있습니다. 설정은 상단의 설정 버튼에서 엽니다.

## 실제 변경 사항

- 별도 재생바와 그 코드 제거. 원래 YouTube 화면과 플레이어 및 순정 버튼을 사용합니다. 버튼 확대는 기존 설정으로 끌 수 있습니다.
- Morphe NavigationBarPatch의 기존 숨김 경로에서 Home, Shorts, Create, Subscriptions, Notifications를 전용 프로필에서 숨기도록 변경. 검색과 설정 접근 및 내 탭 길게 누르기 계정 메뉴 유지.
- 전용 프로필의 시작 페이지 기본값은 FEplaylist_aggregation. 로그인한 상태에서 FElibrary(내 페이지) 네이티브 명령을 재생목록 화면으로 바꾸며, 명령 라우터를 거치지 않는 경우에는 페이지 후킹으로 이동을 다시 시도합니다. 로그아웃 및 시크릿 상태의 계정 메뉴는 보존.
- 내 재생목록 페이지에 있는 저장된 목록 카드에는 실제 Morphe의 PlaylistCardSource 식별 코드와 네이티브 WatchPlaylistEndpoint 전체 재생 명령을 연결. 목록 ID를 알아낼 수 없는 경우 원래 클릭 유지. 서버가 실제 전체 재생 명령을 받아들이는지는 기기 검증 필요.
- 실제 원본 incognito controller와 원본 명령의 서버 발급 visitor ID를 재사용. 서버 데이터에서 ID를 받으면 로그인 계정의 검색창을 닫고 기존 YouTube 계정 전환을 시도. ID가 아직 없는 최초 검색에서는 기존 계정 메뉴를 요청하여 실제 서버 명령을 기다립니다. 서버 명령을 얻지 못할 경우 수동 시크릿 활성화를 안내하고 로그인 검색을 차단합니다. 다른 검색 경로와 서버 시청기록 전송까지 완벽히 차단된다고 주장하지 않습니다. 시크릿 진입을 확인하고 앱 창에 포커스가 오면 기존 검색 버튼 동작을 요청합니다. 시크릿에서 내 탭을 짧게 누르면 원래 계정으로 복귀를 요청합니다. 직접 종료해도 재생목록으로 이동을 시도합니다. 길게 누르면 기존 계정 메뉴가 열립니다. 전환 대기는 제한되어 있으며 앱 프로세스 종료 시 예약은 사라집니다.
- 네이티브 miniplayer session 복구와 별도 시크릿 세션 동안 개인 목록 스냅샷 보호. 실제 네이티브 목록 헤더의 repeat(int), shuffle(boolean) 상태를 계정+목록별로 저장합니다. 셔플 버튼 클릭은 서버 목록 새로고침과 로컬 토글로 나뉘기 전에 감지합니다. 서버가 변경을 거부하면 저장값과 실제 동작이 다를 수 있습니다. 다음에 동일한 목록을 열고 헤더의 순정 버튼이 활성화되어 화면에 보일 때 해당 값을 복구하려고 시도합니다. 헤더가 없거나 서버가 버튼을 비활성화하면 자동 복구는 제한됩니다. 실제 셔플 순서는 기존 YouTube가 새로 결정합니다.
- 기존 순정 PiP 및 제어 버튼과 Android 시스템이 지원하는 PiP 크기 조정. 위젯은 기존 활성 MediaSession에 연결. 위젯은 영상/검색어를 별도 저장하지 않습니다.
- 재생목록 자체의 즐겨찾기 고정/순서 변경과 독자적인 PiP 확대 기능은 아직 구현되지 않았습니다. 재생목록 내부 영상 순서 변경은 Morphe의 기존 기능을 사용합니다.
- 실기기/에뮬레이터가 연결되지 않았으므로 앱 실행, 계정 로그인, 실제 서버 명령 및 화면, 시크릿 기록, 전원 차단 후 복구 검증은 아직 필요합니다. 정적 DEX 검사 결과는 VALIDATION.md에 기록합니다.

## 소스 재현

이 ZIP은 pinned Morphe release source (GPLv3 + 원래 NOTICE), 변경 overlay, 빌드/검사 도구입니다. 원본 APK나 계정 정보는 포함하지 않습니다.
https://github.com/MorpheApp/morphe-patches/tree/99002f12e624a9003d5379faf25a22adb9d04aa1

- upstream-source.tar.gz를 압축 해제하고 `python3 prepare_native.py morphe-patches-99002f12e624a9003d5379faf25a22adb9d04aa1`를 실행합니다.
- JDK 21, JDK 17 toolchain, Gradle 9.9.4, Android SDK Platform 37.0 / Build Tools 36,37 준비.
- upstream 폴더에서 `./gradlew :patches:buildAndroid -PpatchesName="YouTube Library"`
- `patches/build/libs/patches-0.8.0.mpp`가 결과입니다.
- tests/ApplyNativeBundle.java는 원본 APK로 실제 패치 및 SDK DEX 검증을 실행합니다.
- 공식 Morphe 후속 버전으로는 네이티브 심볼 재검증 및 통합 빌드가 필요합니다.
