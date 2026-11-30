# CINEMA BATTLE LIVE — Sparkling Black Christmas Edition

T-Party Season 2 영화 이미지 퀴즈. **본게임 13문제 + 보너스 9문제**, 진행자/TV/참가자 휴대폰 3개 모드. 크리스마스 밤하늘 테마, 정답 공개 축하 효과, 우승 발표, 버저 효과음, 문제별 OST 파일 링크 지원.

## 게임 규칙
- 정답 팀 **+100점**. 오답은 **감점 없음**.
- 한 팀이 오답이면 해당 팀 전체의 버저가 잠깁니다. 다른 세 팀이 각각 한 번씩 오답을 내면 제한이 초기화됩니다.
- 선착순은 Supabase 서버가 접수한 순서를 기준으로 합니다. 인터넷 환경에 따른 지연은 있을 수 있습니다.
- 진행자만 정답 판정과 점수 변경을 할 수 있도록 진행자 전용 키를 사용합니다. 해당 키는 공개하지 마세요.

## Supabase 설정
1. 새로운 프로젝트 생성: Data API 켜기, 새 테이블에 자동 API 접근 허용 끄기, 새 테이블 RLS 자동 활성화 켜기 권장.
2. 프로젝트의 SQL Editor에 동봉된 `supabase.sql` 전체를 실행합니다. 동일 스키마가 있는 경우 수정된 함수를 재적용합니다.
3. Supabase의 Project URL 및 공개 가능한 **publishable key 또는 legacy anon key**를 `config.js`에 설정합니다. 프로젝트 데이터베이스 비밀번호, `service_role` 또는 secret key는 절대 여기에 넣지 마세요.
4. 데이터 API가 함수 호출을 허용하는지 확인하고, 방 생성부터 실제 기기 테스트까지 진행합니다.

## GitHub Pages
1. ZIP을 압축 해제해 파일 전체를 GitHub 저장소의 루트에 업로드합니다 (`index.html`, `config.js`, `supabase.sql`, `questions.json`, `images/`, `audio/`).
2. 저장소의 Settings → Pages → Deploy from a branch → main / (root) 설정으로 배포합니다.
3. `?mode=host`로 진행자가 새 방을 만듭니다. TV는 진행자 페이지에서 안내하는 `?mode=screen&room=...`, 휴대폰은 `?mode=player&room=...` 주소로 접속합니다.
4. 세 모드는 팝업 없이 각자 URL로 실행됩니다. 실제 기기 2대 이상에서 정답 버저, 팀 잠금, 점수 동기화를 확인하세요.

## 영화 장면·포스터·OST
- 각 문제의 이미지를 `images/m1.jpg`, `images/m1-poster.jpg`처럼 올려 진행자 화면에서 경로를 입력합니다.
- 이용 권한이 있는 OST 파일만 `audio/m1.mp3`처럼 등록할 수 있습니다. 음악은 자동 포함되어 있지 않습니다. 스트리밍 서비스의 영상/음원 링크를 직접 재생하는 기능은 아닙니다.
- 공개 GitHub Pages에 업로드한 영화 이미지와 음원은 다른 사람도 접근할 수 있습니다. 저작권 및 공개 배포 권한을 확인하세요.
- 음원과 브라우저 효과음은 자동재생 정책의 영향을 받으므로 진행자와 스크린에서 `소리 켜기`를 한 번 눌러야 합니다.

## 테스트 및 보안
- 이 배포 파일의 JavaScript 문법은 검사했지만, 실제 Supabase 프로젝트 연결과 TV/휴대폰 실기기 동작은 별도 테스트가 필요합니다.
- 참가자 이름과 팀 정보가 서버에 저장되므로 참가자에게 안내하세요.
