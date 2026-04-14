# 스피킹짐 루틴 체크리스트 PWA

Speaking Gym with Noah - 루틴 체크리스트 & 달력 앱

## 파일 목록
- `speaking_gym_checklist_v6_pwa.html` - 메인 앱
- `manifest.json` - PWA 설정
- `sw.js` - 서비스 워커 (오프라인 지원)
- `icon-192.png` - 앱 아이콘 (소)
- `icon-512.png` - 앱 아이콘 (대)

## GitHub Pages 배포 방법

### 1단계 - GitHub 저장소 만들기
1. https://github.com 접속 후 로그인 (없으면 가입)
2. 우측 상단 `+` → `New repository`
3. Repository name: `sggym-checklist`
4. Public 선택 → `Create repository`

### 2단계 - 파일 올리기
1. 저장소 페이지에서 `uploading an existing file` 클릭
2. 위 파일 5개 모두 드래그 앤 드롭
3. `Commit changes` 클릭

### 3단계 - GitHub Pages 활성화
1. 저장소 → `Settings` 탭
2. 왼쪽 메뉴 `Pages`
3. Source: `Deploy from a branch`
4. Branch: `main` / `/ (root)` 선택 → `Save`
5. 1~2분 후 URL 생성됨
   → `https://[내아이디].github.io/sggym-checklist/speaking_gym_checklist_v6_pwa.html`

### 4단계 - 갤럭시 홈화면에 설치
1. 크롬(Chrome)으로 위 URL 접속
2. 앱 상단에 초록색 `앱 설치` 버튼 클릭
   (또는 크롬 우측 상단 메뉴 → `홈 화면에 추가`)
3. 홈화면에 스피킹짐 아이콘 생성 완료!

## 특징
- 오프라인에서도 작동 (서비스 워커)
- 홈화면 아이콘으로 실행 가능
- 전체화면 앱처럼 동작
- 데이터는 기기 브라우저에 자동 저장
