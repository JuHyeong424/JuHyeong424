<h1 align="center">장주형 · Jang Ju Hyeong</h1>

<p align="center">
  웹에서 시작해 Electron과 React Native로 네이티브 영역까지 만드는 개발자입니다.<br/>
  실제 사용자의 문제를 정의하고, 측정 기준을 먼저 세운 뒤, 수치로 확인하며 개선합니다.
</p>

<p align="center">
  <a href="mailto:wkdwngud963@gmail.com"><img src="https://img.shields.io/badge/Email-wkdwngud963%40gmail.com-EA4335?style=flat&logo=gmail&logoColor=white"/></a>
  <a href="https://j-brothers.tistory.com"><img src="https://img.shields.io/badge/Blog-j--brothers.tistory.com-000000?style=flat&logo=tistory&logoColor=white"/></a>
</p>

---

## 🎮 DFGG · 롤 실시간 아이템 추천 데스크톱 앱

<a href="https://dfgg.pro">Website</a> · <a href="https://github.com/woowacourse-teams/2026-dfgg">GitHub</a> · <a href="https://j-brothers.tistory.com/category/%EC%9A%B0%EC%95%84%ED%95%9C%ED%85%8C%ED%81%AC%EC%BD%94%EC%8A%A4%208%EA%B8%B0/DFGG">Blog</a> · 2026.08 ~ 현재 · 우아한테크코스 4인 팀 프로젝트, 팀장

양 팀 10명의 조합을 읽어 게임 화면 위 오버레이로 다음 아이템을 실시간 추천하는 Windows 앱입니다.
**사용자 174명 · 게임 4,386판 · 7일 내 재방문율 51% · WAU 65명**

| 문제 | 결과 |
|---|---|
| [롤 클라이언트 연결 안정화](https://j-brothers.tistory.com/281) (LCU WebSocket) | 연결 실패율 46% → 0.5% |
| [전체 화면에서 가려지는 오버레이](https://j-brothers.tistory.com/285) (game.cfg 자동 전환) | 오버레이 미사용 67% → 1% |
| [게임 성능을 지키는 하이라이트 자동 생성](https://j-brothers.tistory.com/287) (WGC, FFmpeg) | FFmpeg 128MB → 4.69MB, 쇼츠 홍보로 주간 설치 약 10건 → 59건 |
| [증강 카드 인식 메모리 절감](https://j-brothers.tistory.com/289) (OCR → 이미지 비교) | 메모리 755~822MB → 455~565MB |
| [롤 클라이언트를 따라 움직이는 도킹 창](https://j-brothers.tistory.com/286) (FFI, Win32 API) | 사용자 90%가 기본 도킹 유지 |

`TypeScript` `React` `Electron` `WebSocket` `webpack` `koffi(Win32)` `FFmpeg` `Sentry` `PostHog`

## 📖 톨리 · 성경 암송 iOS·Android 앱

<a href="https://github.com/tolli-dev/tolli_FE">GitHub</a> · <a href="https://j-brothers.tistory.com/category/%EC%9A%B0%EC%95%84%ED%95%9C%ED%85%8C%ED%81%AC%EC%BD%94%EC%8A%A4%208%EA%B8%B0/%ED%86%A8%EB%A6%AC">Blog</a> · 2026.05 ~ 현재 · 한동대 창업팀 외부 개발자, 프론트엔드

Next.js 웹을 React Native(Expo) 웹뷰로 감싼 앱으로, Google Play 출시를 맡았습니다.
**가입자 504명 · 학습 기준 MAU 41명 · WAU 18명**

- [오프라인 상황을 네이티브와 웹으로 나눠 처리](https://j-brothers.tistory.com/268)
- [웹뷰에서 막힌 카카오 로그인을 네이티브 SDK로 해결](https://j-brothers.tistory.com/262)
- [소리와 파형이 어긋나지 않는 Web Audio 녹음](https://j-brothers.tistory.com/266)

`Next.js` `TypeScript` `Tailwind CSS` `React Native(Expo)` `WebView` `Web Audio API`

---

## 🌱 Open Source

- [nodejs/node #67661](https://github.com/nodejs/node/pull/67661) (Merged) · tls: `sessionTimeout`에 `-0`이 들어오면 프로세스가 abort되던 문제 수정
- [nodejs/node #67662](https://github.com/nodejs/node/pull/67662) (Merged) · dgram: 버퍼 크기에 `-0`이 들어오면 프로세스가 abort되던 문제 수정

## 🎤 Activities

- **우아한테크코스 8기 프론트엔드** (2026.02 ~ 현재)
  - 테코톡: [Electron은 왜 메인과 렌더러 프로세스를 나눴을까](https://j-brothers.tistory.com/278)
  - 원정대: [XHR과 fetch 내부 동작 분석](https://j-brothers.tistory.com/category/%EC%9A%B0%EC%95%84%ED%95%9C%ED%85%8C%ED%81%AC%EC%BD%94%EC%8A%A4%208%EA%B8%B0/%EC%9B%90%EC%A0%95%EB%8C%80)
- **카카오테크 캠퍼스 3기 프론트엔드** (2025.04 ~ 2025.11)
- **멋쟁이사자처럼 프론트엔드** (2025.03 ~ 2025.12)

## 🛠️ Tech Stack

<p>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white"/>
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black"/>
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/Electron-47848F?style=flat&logo=electron&logoColor=white"/>
  <img src="https://img.shields.io/badge/React_Native-61DAFB?style=flat&logo=react&logoColor=black"/>
  <img src="https://img.shields.io/badge/Expo-000020?style=flat&logo=expo&logoColor=white"/>
  <img src="https://img.shields.io/badge/Node.js-5FA04E?style=flat&logo=nodedotjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white"/>
</p>

<p align="right">
  <a href="https://www.acmicpc.net/user/jjh0424"><img src="http://mazassumnida.wtf/api/mini/generate_badge?boj=jjh0424" alt="Baekjoon Tier" height="20"/></a>
</p>

<sub>수치는 2026.12.06 기준입니다.</sub>
