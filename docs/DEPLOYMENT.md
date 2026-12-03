# 배포

## Pages 배포

`.github/workflows/deploy.yml` 이 맡는다.

- 트리거: `main` 브랜치 push, 매월 1일 00:00 UTC(cron), 수동 실행
- 빌드: Node.js 22, `npm ci`, `npm run build`, `dist/` 를 Pages 산출물로 업로드
- 배포: `actions/deploy-pages`

월 1회 재빌드는 연차 표기를 갱신하려는 것이다. 연차는 `src/config.ts` 의 `careerYear()` 가 빌드 시점의 날짜로 계산한다(`CAREER_START` 기준).

사이트 주소는 `astro.config.mjs` 의 `site` 이고, `public/robots.txt` 가 sitemap 위치를 가리킨다.

## 배포 스크립트

`npm run deploy` 는 `scripts/deploy.sh` 를 실행한다. 순서는 다음과 같다.

1. `origin` 이 이 저장소인지 확인한다
2. `gh` 로그인 계정이 저장소 소유자이고 쓰기 권한이 있는지 확인한다
3. 현재 브랜치가 `main` 이고 원격에 없는 커밋이 로컬에 빠져 있지 않은지 확인한다
4. `npm run build` 로 빌드를 확인한다(실패하면 중단)
5. 변경이 있으면 인자로 받은 메시지로 커밋한다
6. push 한다
7. 배포 워크플로 실행을 기다리고 결과를 알린다

옵션: 메시지 인자 하나(커밋 메시지), `--no-watch`(배포 결과를 기다리지 않음). 인증은 `gh auth login` 으로 하며 스크립트에 토큰을 넣지 않는다. 소유자가 아닌 계정은 중간에 중단되고, 그 전에 GitHub 가 쓰기 권한 없는 push 를 거부한다.

## 노션 경력 기간 갱신

`.github/workflows/notion-career.yml` 이 매월 1일 00:00 UTC(와 수동 실행)에 `scripts/notion-career.ts` 를 돈다. 노션 이력서의 "총 경력 N년 N개월"과 재직 중 회사의 근무 기간 표기를 이번 달 기준으로 고친다. 노션 토큰(`NOTION_TOKEN`)과 대상 페이지 ID(`NOTION_PAGE_ID`)는 GitHub Actions 시크릿으로 넣는다.

경력 구간은 스크립트 위쪽 `CAREERS` 배열이다. 이직·퇴사로 경력이 바뀌면 이 배열과 `src/config.ts` 의 `CAREER_START` 를 함께 확인한다.

스크립트는 `--dry` 로 쓰기 없이 실행해 볼 수 있다(스크립트 머리 주석 기준).
