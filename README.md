# 내 방 어지름 유형 테스트

@darani.zip(다라니 | 사부작 자취일기) 팔로워 유입용 1분 자가진단 테스트.

- 6문항 → 5개 유형 중 하나 + 오늘 10분 처방전
- 결과 카드(1080×1920) 저장·공유 → 스토리 공유로 계정 유입
- 빌드 없는 정적 사이트 (`index.html` 하나 + `og.png`)

## 배포
Cloudflare Pages (Git 연동). `main`에 push하면 자동 배포.
- 빌드 명령: 없음 / 출력 디렉터리: `/`
- 주소: https://darani-room-test.pages.dev

## 메모
- 프로젝트 이름(주소)이 바뀌면 `index.html`의 `og:url`, `og:image` 2곳도 같이 수정
- 링크 미리보기 이미지: `og.png` (1200×630)
