# 27학년도 유민이 미대 입시전략 인사이트

미대 수시 지원 후보 학과별 일정·입결·경쟁률을 한눈에 보는 모바일 전용 웹 대시보드입니다.

- **홈** — 지원 후보 요약, 다가오는 실기 일정(D-day), 학교·학과 바로가기(지원수준/지원가능성 정렬)
- **인사이트** — 학과별 상세 페이지(좌우 플리킹), D-DAY 실시간 카운트다운, 경쟁률·입결 차트, 수상이력
- **캘린더** — 2026년 7~12월 입시 일정(1단계 발표·실기·면접·최종발표·수시접수)
- **갤러리** — 성유민 작품 15점

## 실행

별도 빌드 없이 `index.html` 단일 파일로 동작합니다. 로컬에서는 정적 서버로 열면 됩니다.

```bash
python -m http.server 8000
# http://localhost:8000 접속
```

차트(Chart.js)와 아이콘(Font Awesome)은 CDN을 사용하므로 인터넷 연결이 필요합니다.

## 배포 (GitHub Pages)

저장소의 **Settings → Pages → Build and deployment**에서 Source를 `Deploy from a branch`,
Branch를 `main` / `/ (root)`로 설정하면 자동 배포됩니다.

© 2026 유민입시전략 (by.맹이뿌지). All rights reserved.
