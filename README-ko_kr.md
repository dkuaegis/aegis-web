# Aegis Web

[English](./README.md) | 한국어

Aegis Web은 단국대학교 개발·보안 중앙동아리 **Aegis**의 회원 가입과 스터디 운영을 위한 웹 서비스입니다. 학생은 동아리에 가입한 뒤 관심 있는 스터디를 찾아 신청하고 출석 코드를 입력합니다. 스터디장은 같은 사이트에서 지원서를 검토하고 회차별 출석 현황을 확인합니다.

[dkuaegis.org 바로가기](https://dkuaegis.org/) · [기술적 의사결정](#기술적-의사결정) · [로컬 개발](#로컬-개발)

![동아리 가입과 자주 묻는 질문으로 연결되는 Aegis 홈 화면](docs/screenshots/home-ko.webp)

## 주요 기능

한국어와 영어를 지원합니다. 로그인 없이도 회원 전용 기능을 살펴볼 수 있도록 아래 모바일 화면은 예시 데이터로 캡처했습니다.

| 동아리 가입 | 스터디 | 마이페이지 |
| :---: | :---: | :---: |
| <img src="docs/screenshots/join-ko.webp" width="270" alt="가입 5단계 중 3단계에서 유입 경로를 선택하고 가입 이유를 입력한 화면"> | <img src="docs/screenshots/study-ko.webp" width="270" alt="카테고리별 필터, 모임 일정, 모집 인원이 표시된 스터디 목록"> | <img src="docs/screenshots/mypage-ko.webp" width="270" alt="QR 코드 버튼, 쿠폰, 순위, 포인트 기록이 있는 마이페이지"> |

- **[동아리 가입](app/routes/join/)** — Google 로그인 후 회칙 동의, 인적사항 입력, 설문, 팀채팅방 가입을 거쳐 회비를 납부합니다. 쿠폰을 적용하고 운영진의 입금 확인 여부도 볼 수 있습니다.
- **[스터디 신청과 운영](app/routes/study/)** — 선착순 스터디는 바로 참여하고, 지원서가 필요한 스터디는 신청 후 심사 결과를 확인합니다. 스터디장은 출석 코드를 발급하고 회차별 출석부를 관리합니다.
- **[활동 기록과 혜택](app/routes/mypage/)** — 행사장에서 QR 코드를 제시하고, 활동으로 모은 포인트와 순위를 확인합니다. 포인트는 경품 뽑기에 사용할 수 있습니다.

## 기술적 의사결정

### 여러 앱의 회원 상태를 한곳에서 관리하기

[가입, 스터디, 마이페이지를 하나의 앱으로 통합](https://github.com/dkuaegis/aegis-web/commit/c42128d39e0747a3d5f62a3978689fd8c19bff23)한 뒤 각 기능이 [공통 레이아웃](app/routes/site-layout.tsx)과 [세션 상태](app/lib/session.ts)를 공유하도록 구성했습니다. 헤더와 라우트가 동시에 회원 상태를 확인하면 진행 중인 `/auth/check` 요청 하나를 함께 사용합니다. 회비 납부가 확인되면 회원 상태를 갱신해 새 회원이 스터디에 접근할 수 있도록 합니다.

### 로그인 후 공유받은 스터디로 돌아가기

[스터디 목록](app/routes/study/list.tsx)은 필터를 URL에 저장합니다. 예를 들어 `/study?category=WEB`을 공유하면 웹 개발 스터디만 모아 볼 수 있습니다. 링크를 받은 사람이 로그인하지 않은 상태라면 [라우트 가드](app/lib/auth.ts)가 원래 경로와 쿼리 문자열을 `returnTo`에 담아 Google 로그인 중에도 유지합니다.

[로그인 라우트](app/routes/login.tsx)는 복귀할 주소가 같은 사이트 안에 있는지 검사합니다. 회원은 [필터가 적용된 목록으로 돌아가고](https://github.com/dkuaegis/aegis-web/pull/26), 가입을 마치지 않은 사용자는 `/join`으로 이동합니다.

### API 요청을 일관되게 처리하기

[기능별로 나뉘어 있던 API 클라이언트를 통합](https://github.com/dkuaegis/aegis-web/pull/13)해 공통 요청 로직을 한곳으로 모았습니다. 현재는 [Orval](orval.config.ts)이 [OpenAPI 명세](openapi/aegis-server.json)에서 타입이 지정된 함수를 생성합니다. 모든 함수는 [`apiFetch`](app/api/client.ts)를 통해 세션 쿠키, 타임아웃, 오류를 처리합니다. 페이지 이동으로 요청이 취소되면 호출한 쪽에서 `AbortError`로 구분할 수 있습니다.

### 페이지 주소와 누락된 정적 파일을 구분하기

검색 로봇이 동아리 소개를 읽을 수 있도록 [React Router](react-router.config.ts)가 빌드 시점에 홈(`/`)을 HTML로 미리 생성합니다. `/study/42`처럼 앱의 특정 화면에 바로 접속하면 [Nginx](nginx/default.conf)가 `__spa-fallback.html`을 보내고 브라우저에서 React가 화면을 그립니다. `/assets/`에서 파일을 찾지 못한 경우에는 [HTTP 404를 반환](https://github.com/dkuaegis/aegis-web/commit/3368868ea0a9b43cb824076810f3df12ef3c92b6)해 브라우저가 HTML을 자바스크립트로 실행하려는 문제를 방지합니다.

## 아키텍처

| 영역 | 구현 방식 |
| --- | --- |
| [라우팅](app/routes.ts) | React 19, TypeScript, React Router 8을 사용합니다. 각 라우트의 로더가 데이터를 조회하고 액션이 제출된 값을 처리합니다. |
| [화면 구성](app/components/) | Tailwind CSS 4와 [Base UI 기반 공통 컴포넌트](app/components/ui/)를 여러 화면에서 함께 사용합니다. |
| [입력 폼](app/lib/forms.ts) | React Hook Form과 Zod로 입력값을 검증하고 [선택한 언어](app/i18n/)로 오류를 안내합니다. |
| [API 연동](app/api/) | 브라우저에서 라우트 로더와 액션이 자동 생성된 API 클라이언트를 호출합니다. |
| [빌드](vite.config.ts) | Vite 8로 정적 파일을 생성합니다. 운영 환경에서는 별도 Node.js 서버 없이 Nginx가 파일을 제공합니다. |

## 로컬 개발

Node.js 26.x와 [`package.json`](package.json)의 `packageManager`에 명시된 pnpm 버전을 사용합니다. 저장소 루트에서 다음 명령을 실행하세요.

```sh
pnpm install --frozen-lockfile
cp .env.example .env
pnpm dev
```

Vite가 터미널에 출력한 주소로 접속하세요. [`.env.example`](.env.example)의 기본 API 주소는 `https://dev-api.dkuaegis.org`입니다. 로컬 백엔드를 사용하려면 `.env`에 `VITE_API_URL=http://localhost:8080`을 설정하고 Vite를 다시 시작하세요. 로그인과 회원 기능을 사용하려면 백엔드에 연결할 수 있어야 하고, 백엔드의 CORS 설정에서 개발 서버의 출처와 쿠키를 포함한 요청을 허용해야 합니다.

<details>
<summary>개발 명령어와 API 클라이언트 생성</summary>

| 명령어 | 용도 |
| --- | --- |
| `pnpm dev` | 개발 서버 실행 |
| `pnpm typecheck` | 라우트 타입 생성 및 TypeScript 타입 검사 |
| `pnpm build` | 타입 검사 후 `build/client`에 운영용 파일 생성 |
| `pnpm preview` | 로컬 `.env` 설정으로 마지막 빌드 미리보기 |
| `pnpm check:ci` | 파일을 수정하지 않고 Biome 검사 실행 |
| `pnpm lint` | Biome 린트 검사 |
| `pnpm format` | 파일에 포맷 적용 |
| `pnpm check` | Biome 검사 및 자동 수정 적용 |
| `pnpm i18n:check` | 영문·국문 번역 파일과 번역 키 일치 여부 검사 |
| `pnpm knip` | 사용하지 않는 파일, 내보낸 항목, 의존성 확인 |
| `pnpm api:fetch` | `http://localhost:8080/docs/api`에서 OpenAPI 명세 갱신. 다른 주소는 `pnpm api:fetch <url>`로 지정 |
| `pnpm api:generate` | 저장된 명세로 `app/api/generated`에 클라이언트 재생성 |

API가 변경되면 `pnpm api:fetch`로 명세를 갱신한 다음 `pnpm api:generate`를 실행하세요. 재생성 시 `app/api/generated` 안의 변경 사항은 덮어쓰므로 공통 요청 로직은 [`app/api/client.ts`](app/api/client.ts)에서 수정하세요.

</details>

<details>
<summary>라우트와 소스 코드 위치</summary>

| 경로 | 소스 코드 |
| --- | --- |
| `/` | [홈과 자주 묻는 질문](app/routes/home.tsx) |
| `/login` | [Google 로그인과 원래 화면으로 복귀](app/routes/login.tsx) |
| `/auth/continue` | [기존 로그인 링크 호환 처리](app/routes/auth-continue.tsx) |
| `/join/*` | [가입 단계](app/routes/join/)와 [입력 폼](app/components/join/) |
| `/study/*` | [스터디 라우트](app/routes/study/)와 [스터디 운영 컴포넌트](app/components/study/) |
| `/mypage/*` | [회원 서비스](app/routes/mypage/)와 [마이페이지 컴포넌트](app/components/mypage/) |

기능별 컴포넌트와 함께 [공통 페이지 상태](app/components/page/)와 [사이트 탐색 메뉴](app/components/site/)를 관리합니다. 공통 유틸리티는 [`app/lib/`](app/lib/), 빌드와 검증 도구는 [`scripts/`](scripts/)에 있습니다.

</details>

## 배포

[검사 워크플로](.github/workflows/check.yaml)는 풀 리퀘스트와 `dev`, `main` 브랜치 푸시에서 Biome, Knip, 운영 빌드를 실행합니다. 변경 경로가 [배포 워크플로](.github/workflows/build_and_deploy.yaml)의 조건에 해당하면 `linux/arm64` 이미지를 GitHub Container Registry에 게시하고 Coolify를 통해 개발 환경(`dev`) 또는 운영 환경(`main`)에 배포합니다.

<details>
<summary>컨테이너 환경 변수</summary>

[Dockerfile](Dockerfile)로 사이트를 한 번 빌드하면 같은 이미지를 두 환경에서 사용할 수 있습니다. 컨테이너가 시작될 때 [시작 스크립트](docker/40-runtime-config.sh)가 [클라이언트에서 사용하는 설정값](scripts/runtimeEnvPlugin.ts)을 HTML에 삽입합니다. 시작하려면 아래 세 값이 모두 필요합니다.

| 변수 | 용도 |
| --- | --- |
| `VITE_API_URL` | 백엔드 API 기본 주소 |
| `VITE_ADMIN_ACCOUNT_HOLDER_KO` | 회비 납부 화면의 한국어 예금주명 |
| `VITE_ADMIN_ACCOUNT_HOLDER_EN` | 회비 납부 화면의 영어 예금주명 |

회비 문의 연락처와 카카오톡 채팅방 링크는 [`.env.example`](.env.example)을 참고하세요. **브라우저에 전달되는 값은 누구나 볼 수 있습니다.** `VITE_*` 변수에 비밀번호, 토큰 등 비밀 정보를 넣지 마세요.

</details>

<details>
<summary>화면이 비어 있거나 로딩이 끝나지 않을 때</summary>

1. 브라우저 개발자 도구의 콘솔과 네트워크 탭에서 자바스크립트 오류와 실패한 요청을 확인하세요.
2. 운영 환경에서는 페이지 소스의 `<script id="runtime-config">` 안에 `window.__RUNTIME_CONFIG__`가 있는지 확인하세요. 누락됐다면 컨테이너 로그와 필수 환경 변수를 점검하세요.
3. 정적 파일 요청이 404를 반환하면 배포된 HTML이 참조하는 파일이 `build/client/assets`에 있는지 확인하세요.
4. 화면은 보이지만 로그인이나 회원 기능이 동작하지 않으면 `VITE_API_URL`, 백엔드 연결 상태, CORS 설정, 세션 쿠키를 확인하세요.

</details>

## 기여자와 라이선스

[Aegis Web 기여자](https://github.com/dkuaegis/aegis-web/graphs/contributors)들이 함께 개발합니다. [MIT 라이선스](LICENSE)를 따릅니다.
