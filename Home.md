# 🌞 5늘 Wiki

## 🌦 프로젝트 서비스 소개 
- **팀명**: 5늘
- **기간**: 2025년 09월 24일(수) ~ 2025년 10월 29일(수)  
- **목표**: 사용자 현재 위치 날씨를 기반으로 적절한 옷차림 추천을 제공하여 사용자들의 실생활에 필요한 서비스로 자리 잡기

## 🔰 팀원 소개
| 김민지 | 안동원 | 윤정화 | 조석근 | 
| ------ | ----- | ------ | ----- | 
| <div align="center">ESFJ</div> | <div align="center">ISFP</div> | <div align="center">ENFP</div> | <div align="center">INFP<div> | 
| <div align="center">개발자</div> | <div align="center">개발자</div> | <div align="center">개발자</div> | <div align="center">개발자</div> | 

## 🎯 프로젝트 목표
- API 연동, 데이터 처리, supabase 등 백엔드 경험을 통해 개발 역량 강화
- 리액트, Next.js 활용능력 향상

## 🔧 주요기능
- 회원가입 / 로그인
  - 이메일 및 카카오/구글을 연동한 로그인/회원가입 기능

- 메인(홈)
  - 외출예정인 장소(위치)와 시간을 선택할 수 있는 기능
  - 날씨에 맞는 추천 코디(옷차림)를 이미지로 보여주는 기능

- 상세페이지
  - 날씨에 맞는 추천 코디(옷차림)를 사진과 텍스트로 보여주는 기능 (*이용자들이 직접 업로드한 사진 포함*)
  - 마음에 드는 코디를 관심등록(찜)할 수 있는 기능

- 프로필
  - 프로필 사진을 등록/삭제할 수 있는 기능
  - 닉네임 및 나를 소개하는 문장을 적을 수 있는 기능
  - 나의 코디 사진과 텍스트(해시태그)를 업로드할 수 있는 기능
  - 관심등록(찜)한 코디 리스트를 확인할 수 있는 기능

- 날씨 대시보드
  - 현재 위치를 기반으로 날씨를 알려주는 기능
  - 현재 위치를 재설정 할 수 있는 기능

- 계정설정
  - 비밀번호를 변경할 수 있는 기능
  - 로그아웃 기능
  - 회원탈퇴 기능

## 🛠 기술 스택
| 분류         | 기술 스택                 |
| ------------ | --------------------------|
| 언어         |  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=React&logoColor=black"/> <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=Next.js&logoColor=white"/> <img src="https://img.shields.io/badge/Tailwind CSS-06B6D4?style=flat-square&logo=Tailwind CSS&logoColor=white"/> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=TypeScript&logoColor=black"/> |
| OS          | <img src="https://img.shields.io/badge/Windows-1572B6?style=flat-square&logo=windows&logoColor=white"/> <img src="https://img.shields.io/badge/macOS-000000?style=flat-square&logo=apple&logoColor=white"/> |
| 개발환경     | <img src="https://img.shields.io/badge/Visual Studio Code-00B2E3?style=flat-square&logo=vscode&logoColor=white"/> <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white"/> <img src="https://img.shields.io/badge/Bun-000000?style=flat-square&logo=Bun&logoColor=white"/> |
| 디자인       | <img src="https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white"/> |
| 버전관리     | <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=GitHub&logoColor=white"/> <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"/> |
| 커뮤니케이션 | <img src="https://img.shields.io/badge/Discord-5865F2?style=flat-square&logo=discord&logoColor=white"/> <img src="https://img.shields.io/badge/Notion-000000?style=flat-square&logo=notion&logoColor=white"/> |
| 서버 서비스  | <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=Supabase&logoColor=white"/> |
| 배포        | <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=Vercel&logoColor=white"/> |

## 📁 폴더 구조
<details> 
<summary>폴더 구조 보기</summary>
  
```
🌞 5늘
├── 📁 .next
├── 📁 .vscode
│   ├── extention.json
│   └── settings.json
├── 📁 node_modules
├── 🌐 public
├── 📁 src
│   ├── 📁 @types
│   │   └── global.d.ts
│   ├── 📁 app
│   │   ├── 📁 api
│   │   │   ├── 📁 location
│   │   │   │   └── route.ts
│   │   ├── 📁 auth
│   │   │   ├── 📁 callback
│   │   │   │   └── route.ts
│   │   │   ├── 📁 setup
│   │   │   │   └── page.tsx
│   │   │   ├── 📁 signin
│   │   │   │   └── page.tsx
│   │   │   └── 📁 singup
│   │   │   │   └── page.tsx
│   │   ├── 📁 profile
│   │   │   └── page.tsx
│   │   ├── 📁 weather
│   │   │   └── page.tsx
│   │   ├── layout.tsx
│   │   └── page.tsx
│   ├── 📁 components
│   │   ├── 📁 ui
│   │   │   ├── Button.tsx
│   │   │   ├── CodiList.tsx
│   │   │   ├── FavoriteCodiList.tsx
│   │   │   ├── FilterButton.tsx
│   │   │   ├── Frame.tsx
│   │   │   ├── ImageForm.tsx
│   │   │   ├── ImageList.tsx
│   │   │   ├── Input.tsx
│   │   │   ├── Modal.tsx
│   │   │   ├── MyCodiList.tsx
│   │   │   ├── NavigationBar.tsx
│   │   │   ├── Notification.tsx
│   │   │   ├── OnboardingModal.tsx
│   │   │   ├── ProfileSheet.tsx
│   │   │   ├── ProfileTab.tsx
│   │   │   ├── Section.tsx
│   │   │   ├── SnsButton.tsx
│   │   │   ├── Spinner.tsx
│   │   │   └── WeatherDashboard.tsx
│   │   └── index.ts
│   ├── 📁 hooks
│   │   ├── useGeoLocation.ts
│   ├── 📁 libs
│   │   ├── 📁 supabase
│   │   │   ├── client.ts
│   │   │   ├── codistore.ts
│   │   │   ├── database.types.ts
│   │   │   └── server.ts
│   │   ├── getLocation.ts
│   │   └── getWeather.ts
│   ├── 📁 styles
│   │   └── main.css
│   ├── 📁 utils
│   │   ├── getWeatherCondition.ts
│   │   ├── index.ts
│   │   └── tw.ts
├── (.env.local)
├── .gitignore
├── .prettierrc
├── bun.lock
├── eslint.config.mjs
├── next-env.d.ts
├── next.config.ts
├── package.json
├── postcss.config.mjs
├── pull_request_template.md
├── README.md   
└── tsconfig.json
              
```
</details>

## 🔗 주요 링크
- **배포사이트**: [배포사이트](https://final-project-team-5-35xj6pvmd-icejacks-projects.vercel.app/)
- **GitHub Repository**: [깃허브 레포](https://github.com/FRONTENDBOOTCAMP-14th/Final-Project-Team-5)
- **Notion 문서**: [팀 노션 페이지](https://www.notion.so/5-27773873401a809f900fdb8997538b3e?source=copy_link)
- **피그마 시안**: [피그마 시안](https://www.figma.com/design/lh07M4GQXyWqSh0JeTDNl4/weather-clothing?node-id=0-1&t=Rvx5ZngmZiR7lG9H-0)

## 📋 Wiki 페이지 목록
- **[Home](Home)** - 프로젝트 개요 (현재 페이지)
- **[스프린트](스프린트)** - 주차별 목표 및 진행 계획
- **[컨벤션](컨벤션)** - 코딩 컨벤션 및 개발 규칙
- **[폴더 구조](폴더-구조)** - 프로젝트 폴더 구조
- **[프로젝트 DB구조](프로젝트-DB구조)** - 프로젝트 DB 구조
- **[회고](회고)** - 프로젝트 회고
- **[회의](회의)** - 회의록 및 논의사항 기록