# Cinema Battle 업데이트 패키지

이 폴더는 GitHub 저장소에 바로 업로드할 수 있도록 정리한 패키지입니다.

## 포함 파일
- `index.html` : 업데이트된 시네마 배틀 메인 파일
- `images/scenes/` : 스포 방지용 난수 파일명으로 바꾼 문제 장면 이미지 22장
- `images/reveal/` : 정답 공개용 제목 카드 22장 (공식 포스터 대신 사용)
- `questions_manifest.json` : 최종 문제 데이터
- `file_mapping.csv` : 원본 파일명 ↔ 업로드용 파일명 대응표
- `extras_unused/05_라이온킹_01_00_00.png` : 중복으로 들어 있던 사용 안 한 장면 이미지
- `config.js.example` : 예시 파일

## GitHub에 올릴 때
1. 기존 저장소에서 `index.html`을 이 폴더의 `index.html`로 교체
2. `images` 폴더를 통째로 업로드 (기존 `images` 폴더가 있으면 병합 또는 교체)
3. **기존 `config.js`는 그대로 유지**
   - 이미 Supabase 값이 들어 있다면 덮어쓰지 마세요.
   - 저장소에 `config.js`가 없다면 `config.js.example`를 복사해서 `config.js`로 이름 바꾸고 실제 값을 넣으세요.
4. 업로드 후 Commit changes
5. GitHub Pages가 자동 재배포되면 강력 새로고침(Ctrl+Shift+R)

## 참고
- 정답 공개 이미지는 저작권 이슈를 피하기 위해 공식 포스터 복제 대신 제목 카드로 구성했습니다.
- 오답 감점 없음 / 정답 +100점 / 오답 팀 재도전 제한 규칙은 기존대로 유지됩니다.
