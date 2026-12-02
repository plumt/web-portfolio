# 콘텐츠 추가·수정

사이트의 글과 목록은 코드가 아니라 데이터 파일에 있다.

## 앱 (`src/data.ts` 의 `apps`)

항목 필드: `name`, `path`, `desc`, `chips`.

- 아이콘: `src/assets/apps/<path>.png` 가 있으면 표시한다. 없으면 아이콘 없이 나온다
- 문서 링크: `path` 가 같은 파일의 `DOC_APPS` 집합에 있어야 공개 문서 저장소의 해당 앱 폴더로 링크된다. 공개 문서가 생긴 앱만 추가한다
- 설명은 출시 상태를 실제와 맞춘다. 프로젝트 페이지 상단 문구(`src/pages/projects.astro`)의 앱 개수·출시 상태 설명도 함께 확인한다

## SDK (`src/data.ts` 의 `sdks`)

공개 배포한 SDK 만 올린다. 항목 필드: `title`, `meta`(모듈과 좌표), `url`, `mavenUrl`, `desc`, `chips`. 새 SDK 는 배열에 항목을 추가하면 `sdk` 페이지에 나온다.

## 경력기술서 (`src/careers.ts`)

`base` 배열의 항목이 `cv` 목록과 `cv/<slug>` 상세 페이지가 된다. 환경 정보는 같은 파일의 `env` 에서 `slug` 로 연결한다. 스크린샷은 `src/assets/projects/<slug>/` 에 넣으면 파일명 순으로 상세 페이지에 나온다.

## 프로필·연차 (`src/config.ts`)

`PROFILE` 에 이름과 외부 링크가 있다. 연차는 `CAREER_START` 로 계산한다. 새 연락처나 개인정보를 이 파일 밖에 추가하지 않는다.

## 인프라·자동화 (`src/data.ts` 의 `infra`, `automations`, `stats`)

`lab` 페이지와 홈의 통계가 쓴다. 수치는 실제로 센 값만 쓴다.
