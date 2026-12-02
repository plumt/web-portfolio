# web-portfolio

이윤성의 포트폴리오 사이트(정적). 공개 저장소다.

## 기술 스택

Astro 4, Tailwind CSS 3, daisyUI, MDX, Node.js 22. 배포는 GitHub Pages(GitHub Actions).

## 명령

```bash
npm ci
npm run dev       # astro dev
npm run build     # astro build -> dist/
npm run preview
npm run deploy    # scripts/deploy.sh: 빌드 확인, 커밋, push, 배포 확인(저장소 소유자만)
```

테스트 스크립트는 없다. 빌드가 통과하면 검증으로 본다.

## 구조 요약

- `src/data.ts`: 앱·SDK·인프라·자동화 목록과 통계. 새 앱·SDK 는 배열에 항목을 추가한다
- `src/careers.ts`: 경력기술서 데이터. 스크린샷은 `src/assets/projects/<slug>/` 의 이미지가 파일명 순으로 표시된다
- `src/config.ts`: 사이트 제목, 프로필 링크, 연차 계산
- `src/pages/`, `src/components/`, `src/layouts/`: 화면
- `scripts/`: 배포 스크립트와 노션 경력 기간 갱신 스크립트
- `.github/workflows/`: Pages 배포, 노션 경력 기간 갱신

## 지킬 것

- 공개 저장소다. 토큰·키·`.env` 값을 커밋하지 않는다. 연락처는 `src/config.ts` 의 `PROFILE` 에 이미 있는 것만 쓴다
- 앱 소개는 사실 기준으로 쓴다. 출시 상태(출시·내부 테스트·출시 준비 중)를 실제와 맞춘다
- 앱 아이콘은 `src/assets/apps/<path>.png` 가 있는 앱만 표시된다. 앱 문서 링크는 `src/data.ts` 의 `DOC_APPS` 에 든 앱만 걸린다
- `dist/`, `.astro/`, `node_modules/` 는 커밋하지 않는다

## 문서

| 문서 | 언제 읽나 |
|------|-----------|
| [README.md](README.md) | 사이트 구성과 실행 방법을 처음 볼 때 |
| [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) | 배포 흐름, 워크플로, 배포 스크립트 동작을 확인할 때 |
| [docs/CONTENT.md](docs/CONTENT.md) | 앱·SDK·경력기술서 내용을 추가하거나 고칠 때 |
