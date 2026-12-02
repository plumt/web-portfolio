# web-portfolio

모바일 앱 개발자 이윤성의 포트폴리오 사이트. Astro 와 Tailwind CSS 로 만든 정적 사이트이며 GitHub Pages 로 배포한다. 주소는 <https://portfolio.yslee.kr> 이다.

오픈소스 템플릿 Astrofy(MIT, `LICENSE`)에서 시작했다.

## 구성

| 페이지 | 파일 | 내용 |
|--------|------|------|
| 홈 | `src/pages/index.astro` | 소개와 요약 |
| 앱 | `src/pages/projects.astro` | 만든 앱 목록 |
| SDK | `src/pages/sdk.astro` | 공개 배포 SDK 목록 |
| Infra & AI | `src/pages/lab.astro` | 인프라와 자동화 프로세스 |
| 경력기술서 | `src/pages/cv/` | 프로젝트 목록과 상세 |

표시할 내용은 대부분 `src/data.ts`(앱·SDK·인프라·자동화)와 `src/careers.ts`(경력기술서)에 데이터로 있다. 페이지 파일은 이 데이터를 그리기만 한다.

## 실행

Node.js 22 기준(CI 와 같다).

```bash
npm ci
npm run dev       # 개발 서버
npm run build     # dist/ 에 정적 파일 생성
npm run preview   # 빌드 결과 미리보기
```

## 배포

`main` 에 push 하면 GitHub Actions 가 빌드해 GitHub Pages 에 올린다. 연차 표기를 갱신하려고 매월 1일에도 다시 빌드한다. 자세한 내용은 [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md).

## 문서

개발 규칙과 문서 목차는 [AGENTS.md](AGENTS.md).
