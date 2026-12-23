# MOUL93.github.io

MOUL93 정적 브랜드 홈페이지 및 모바일 게임 랜딩·정책·광고 인증(`app-ads.txt`) 저장소(GitHub Pages, Jekyll 비활성 `.nojekyll`).

## 구조
- `index.html`, `404.html`, `assets/` — 메인 브랜드 페이지(`moospace`) 및 정적 리소스
- `bounce-guardian/` — 바운스 가디언(`~/dev/block-defense`) 랜딩 페이지 및 `privacy.html`
- `app-ads.txt` — AdMob 수익화 인증 파일 (**형식·퍼블리셔 ID 임의 변경 금지**)
- `googlefba58c106a1bd578.html` — Google Search Console 소유권 인증 파일 (**삭제 금지**)

## 규칙
- 빌드 도구 없는 순수 정적 HTML/CSS/에셋 구조를 유지한다.
- `app-ads.txt`와 Google 인증 HTML 파일은 명시적 요청 없이 수정·삭제하지 않는다.
- 수정 후 브라우저 확인이 필요하면 `chrome-devtools` MCP를 사용한다.
