# COLOR ME — 오늘의 마음을 색으로 현상하다

오늘의 감정을 색으로 고르고, 두 색을 섞어 나만의 색 카드를 만드는 싱글 페이지 웹 앱입니다.

`index.html` 한 파일에 스타일과 스크립트가 모두 들어 있어서 서버나 빌드 과정 없이 바로 열립니다.

## 쓰는 법

- 브라우저에서 바로 열면 됩니다: <https://chaeyunnnn.github.io/-/>
- GitHub Pages는 `gh-pages` 브랜치를 배포 소스로 사용합니다. 내용을 고칠 때는 `gh-pages`에도 함께 올려야 사이트에 반영됩니다.
- 기록(앨범)은 서버로 보내지 않고 브라우저 `localStorage`에만 저장됩니다.
- 주간 포스터, 월간 달력, PDF 내보내기는 모두 브라우저 안에서 만들어집니다.

## 구성

- `index.html` — 앱 전체 (HTML + CSS + JS)
- `.nojekyll` — GitHub Pages가 Jekyll 처리를 건너뛰게 하는 파일
