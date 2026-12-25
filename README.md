# 루이젠뷰티 (Luizen Beauty) 공식 홈페이지

제주시 삼화지구·화북일동 내성발톱·문제성 발톱 관리 전문 네일샵 **루이젠뷰티**의 1페이지 공식 홈페이지입니다.
GitHub Pages(무료 정적 호스팅)로 서비스됩니다.

- 예정 주소: https://ozzoo79-bot.github.io/luizenbeauty/
- 저장소: https://github.com/ozzoo79-bot/luizenbeauty

## 파일 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 홈페이지 본문 (CSS·JS·구조화 데이터 포함, 단일 파일) |
| `og-image.png` | SNS·검색 공유 대표 이미지 (1200×630) |
| `apple-touch-icon.png`, `favicon.svg`, `favicon-64.png` | 아이콘 |
| `robots.txt` | 검색엔진·AI 크롤러 허용 + 사이트맵 주소 |
| `sitemap.xml` | 사이트맵 |
| `llms.txt` | AI 검색용 요약 문서 |
| `.nojekyll` | GitHub Pages에서 Jekyll 처리를 건너뛰기 위한 빈 파일 |

## GitHub Pages 배포 방법

1. GitHub에서 `ozzoo79-bot/luizenbeauty` **공개(Public)** 저장소를 만듭니다.
2. 이 폴더의 파일을 모두 저장소 `main` 브랜치 루트에 올립니다.
   (웹 화면: **Add file → Upload files** → 폴더 안 파일 전체 선택 → Commit)
3. 저장소 **Settings → Pages → Build and deployment**에서
   Source를 **Deploy from a branch**, Branch를 **main / (root)**로 선택하고 Save.
4. 1~3분 뒤 https://ozzoo79-bot.github.io/luizenbeauty/ 가 열립니다.

## 수정할 때

- 가격·영업시간·휴무는 `index.html`의 본문과 하단 `application/ld+json`, 그리고 `llms.txt`를 함께 맞춰 주세요.
- 겨울 임시휴무 공지는 `index.html`의 `#vacation-notice`에 있으며, 2027-01-31 00:00 KST 이후 자동으로 숨겨집니다.
- 수정 후 `sitemap.xml`의 `lastmod` 날짜를 갱신하면 검색엔진에 변경을 알리기 좋습니다.
