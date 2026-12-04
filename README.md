<div align="center">

![온기 실험실 · 열의 이동 3D Banner](./docs/assets/banner.svg)

# 온기 실험실 · 열의 이동 3D

**초등 5학년 과학 「열의 이동(전도·대류·복사)」 인터랙티브 3D 가상 실험실**  
*Interactive 3D Heat Transfer Virtual Lab — Conduction, Convection & Radiation*

![JavaScript](https://img.shields.io/badge/JavaScript-ESM_Zero_Build-F7DF1E?style=flat-square&logo=javascript&logoColor=111827) ![Three.js](https://img.shields.io/badge/Three.js-3D_Physics_Lab-EA580C?style=flat-square&logo=threedotjs&logoColor=white) ![Grade](https://img.shields.io/badge/Grade-초등_5학년_과학-0D9488?style=flat-square) [![License: MIT](https://img.shields.io/badge/License-MIT-F97316?style=flat-square)](./LICENSE) [![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-F97316?style=flat-square&logo=githubpages&logoColor=white)](https://ll7098ll.github.io/heat-lab/)

[🌐 라이브 데모](https://ll7098ll.github.io/heat-lab/) · [✨ 핵심 기능](#-핵심-기능) · [🏗️ 아키텍처 & 흐름](#️-아키텍처-및-워크플로) · [📖 상세 문서](#-상세-안내-및-가이드)

</div>

---

## ✨ 핵심 기능

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="./docs/assets/icons/f1.svg" width="32" align="left" hspace="10" alt="전도 · 대류 · 복사 3대 열 이동 3D 실험" />
      <strong>전도 · 대류 · 복사 3대 열 이동 3D 실험</strong><br/><br/>
      금속·유리·나무 막대의 열전도, 물과 공기의 대류 순환, 복사열 전달을 한 화면에서 직접 조작하며 비교합니다.
    </td>
    <td width="50%" valign="top">
      <img src="./docs/assets/icons/f2.svg" width="32" align="left" hspace="10" alt="연속 온도장 컬러맵 & 입자 트레이서" />
      <strong>연속 온도장 컬러맵 & 입자 트레이서</strong><br/><br/>
      온도 변화에 따른 정교한 열화상 색 변화와 대류 흐름 입자(Flow Tracers)를 3D로 직관적으로 관찰합니다.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="./docs/assets/icons/f3.svg" width="32" align="left" hspace="10" alt="교실 수업용 탐구 노트 & 교사용 가이드" />
      <strong>교실 수업용 탐구 노트 & 교사용 가이드</strong><br/><br/>
      학생이 가설·관찰 결과를 기록하는 내장 탐구 노트와 교과서 단원 연계 교사용 지도 문서를 제공합니다.
    </td>
    <td width="50%" valign="top">
      <img src="./docs/assets/icons/f4.svg" width="32" align="left" hspace="10" alt="완전 정적 · 무로그인 교실 즉시 실행" />
      <strong>완전 정적 · 무로그인 교실 즉시 실행</strong><br/><br/>
      외부 API 키나 로그인 없이 태블릿·크롬북 브라우저에서 바로 열어 전체 학급 수업에 투입할 수 있습니다.
    </td>
  </tr>
</table>

---

## 🏗️ 아키텍처 및 워크플로

<div align="center">

![온기 실험실 · 열의 이동 3D Architecture & Workflow](./docs/assets/architecture.svg)

</div>

---

## 📖 상세 안내 및 가이드

## 화면 예시

**고리에서 양쪽으로 퍼지는 전도와 열화상 온도 표시**

![고리의 양쪽 경로와 A·B·C 온도를 보여 주는 전도 실험](docs/images/conduction-ring.jpg)

**물의 대류, 구슬 입자의 움직임과 열원 이동**

![물의 대류와 입자, 이동 가능한 열원을 보여 주는 실험 화면](docs/images/convection-particles.jpg)

기존 프로젝트에서 촬영한 예시 화면입니다. 표시된 수치는 실험 조건과 진행 시간에 따라 달라집니다.

## 주요 기능

| 실험 | 바꿀 수 있는 조건 | 관찰할 내용 |
| --- | --- | --- |
| 고체의 전도 | 직선 막대·ㄱ자 막대·고리·넓은 판, 구리·철·나무 | 연결된 재료를 따라 퍼지는 열, A·B·C 온도 |
| 액체의 대류 | 물의 아래·위 가열, 열원의 좌우·상하 위치 | 따뜻한 물의 상승과 주변 물의 하강, 위 가열과의 차이 |
| 기체의 대류 | 공기의 아래·위 가열, 열원의 좌우·상하 위치 | 난방 위치에 따른 큰 순환과 입자의 작은 운동 |
| 복사 | 거리 1–4칸, 검고 무광·반짝이는 금속 표면, 반사 가림판 | 거리·흡수율에 따른 가열 차이, 가림판을 넣은 뒤 냉각 |

- 가열 세기 1–5단계, 1·2·4배속, 일시정지와 초기화
- 드래그로 시점 회전, 스크롤로 확대, 전체 화면
- 20–100°C의 고정 눈금을 사용하는 열화상 보기
- 물·공기 열원을 드래그하거나, 이동 손잡이에 초점을 둔 뒤 방향키로 조작
- 예상 질문과 관찰 포인트, 생활 속 사례
- 탐구 노트의 브라우저 저장 및 UTF-8 텍스트 다운로드
- 기본 크롬북 절전 모드, 탭을 벗어날 때 자동 일시정지

## 빠른 시작

로컬 실행에는 **Node.js 24.x와 npm**, 실험 화면에는 **WebGL2를 지원하는 Chrome 또는 Edge**를 사용하세요.

이 README와 `package.json`이 있는 폴더에서 실행합니다.

```sh
npm start
```

브라우저에서 [http://127.0.0.1:4188](http://127.0.0.1:4188)을 엽니다. 서버를 종료하려면 터미널에서 `Ctrl+C`를 누르세요. npm 의존성이 없으므로 `npm install`은 필요하지 않습니다.

다른 포트를 쓰려면 Windows PowerShell에서 다음과 같이 실행합니다.

```powershell
$env:PORT = '8080'
npm start
```

macOS·Linux에서는 `PORT=8080 npm start`를 사용합니다. `dist/index.html`을 파일로 직접 열면 ES 모듈이 제한될 수 있으므로 HTTP 서버로 실행하세요.

## 처음 실험하기

1. 상단에서 전도·액체 대류·기체 대류·복사 중 하나를 고릅니다.
2. 실험 조건을 정하고 **가열 시작**을 누릅니다.
3. 온도·색·화살표·입자를 관찰하고 **열화상 보기**로 비교합니다.
4. **지금 관찰한 것 기록하기**를 눌러 관찰 내용을 적습니다.
5. **탐구 노트 → 노트 내려받기**로 결과를 보관합니다.

공정하게 비교하려면 한 번에 한 조건만 바꾸고, 같은 실험 경과 시간에 기록하세요.

## 문서

| 문서 | 내용 |
| --- | --- |
| [사용 안내](docs/USER_GUIDE.md) | 화면 조작, 조건 변경과 초기화, 탐구 노트, 문제 해결 |
| [수업 활용 안내](docs/TEACHER_GUIDE.md) | 40분 수업 예시, 탐구 질문, 학생 기록 양식 |
| [물리 모형과 한계](docs/PHYSICS_MODEL.md) | 계산 방식, 온도 시각화, 해석 시 주의점 |
| [개발 안내](docs/DEVELOPMENT.md) | 파일 구조, 실행·테스트, 수정과 검증 방법 |
| [배포 안내](docs/DEPLOYMENT.md) | 정적 배포, GitHub Pages 설정과 실행 |
| [GitHub 업로드 안내](docs/GITHUB_UPLOAD.md) | 업로드할 위치, 숨김 파일, 웹·Git 업로드 절차 |
| [검증 기록](docs/VALIDATION.md) | 업로드 폴더에서 수행한 검사와 결과 |
| [외부 라이브러리 고지](THIRD_PARTY_NOTICES.md) | Three.js 버전과 MIT 라이선스 원문 |

## 프로젝트 구조

```text
.
├── README.md
├── package.json
├── server.mjs                  # dist/를 제공하는 로컬 HTTP 서버
├── dist/                       # 실제 실행·수정·배포 파일
│   ├── index.html
│   ├── style.css
│   ├── app.js                  # 3D 화면, 조작, 탐구 노트
│   ├── physics.js              # 열 이동 모형
│   ├── conduction.js           # 고체 모양과 전도 연결
│   ├── temperature-field.js    # 물·공기 온도장과 입자 위치
│   ├── temperature-material.js # 온도 셰이더
│   ├── flow-tracers.js         # 대류 입자와 꼬리
│   └── vendor/                # Three.js, OrbitControls, 라이선스
├── tests/physics.test.mjs
├── docs/                       # 안내 문서와 화면 예시
├── .github/workflows/          # 자동 테스트, 수동 Pages 배포
├── .gitignore
├── .gitattributes
└── THIRD_PARTY_NOTICES.md
```

`dist/`는 이 프로젝트에서 편집하는 원본 코드이자 배포 파일입니다. GitHub에 반드시 포함하세요. 별도 `src/` 폴더나 빌드 명령은 없습니다.

## 테스트

```sh
npm test
```

Node.js 기본 테스트 러너로 전도 경로, 재료 비교, 대류, 복사, 온도장과 온도계의 일치, 초기화와 배속 등을 검사합니다. 화면 렌더링과 실제 기기 성능은 별도로 확인해야 합니다.

## 배포

정적 호스팅의 게시 디렉터리를 **`dist/`**로 지정하세요. 서버 측 처리나 외부 API 키가 필요하지 않습니다. GitHub에는 이 폴더의 내용 전체를 저장하고, 웹사이트에는 `dist/`의 내용을 게시합니다.

GitHub Pages용 수동 배포 워크플로도 포함되어 있습니다. 저장소의 Pages 게시 소스를 GitHub Actions로 설정한 뒤 실행하는 방법은 [배포 안내](docs/DEPLOYMENT.md)를 참고하세요.

## 저장과 실행 환경

탐구 노트는 현재 브라우저의 `localStorage`에 최대 100개 저장됩니다. 앱에는 계정·서버 저장·기기 간 동기화 기능이 없습니다. 같은 기기를 사용해도 주소·포트·브라우저가 달라지면 기존 기록이 보이지 않을 수 있으므로 수업 후 텍스트로 내려받으세요.

Three.js는 프로젝트 안에서 제공하며, 앱에 외부 폰트 다운로드·분석 스크립트·외부 API 호출은 포함되어 있지 않습니다. 학교 기기의 WebGL 허용 여부와 실제 ChromeOS 성능은 사용 환경에서 확인해야 합니다.

## 라이선스

Three.js 0.170.0과 OrbitControls의 MIT 라이선스 원문은 [dist/vendor/THREE-LICENSE.txt](dist/vendor/THREE-LICENSE.txt)에 보존되어 있습니다.

이 패키지에는 프로젝트 자체의 별도 라이선스가 지정되어 있지 않습니다. 프로젝트 코드·문서·이미지의 재사용 조건을 명시하려면 소유자가 적절한 라이선스를 선택해 `LICENSE` 파일을 추가하세요. 상세 구분은 [외부 라이브러리 고지](THIRD_PARTY_NOTICES.md)에 있습니다.
