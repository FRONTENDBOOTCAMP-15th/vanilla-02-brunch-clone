# 📋 브런치 스토리

## 1. 프로젝트 소개

### 1-1) 주제
> 기존의 브런치 스토리 서비스의 구조와 흐름을 참고해 이를 클론하는 프로젝트. 실제 서비스에서 제공하는 핵심 기능들을 직접 구현해보며 핵심 기능들을 구현하는데 집중.

### 1-2) 목적
- 글 작성, 게시, 관리 등 기본적인 CRUD 기능을 직접 구현해보는 경험  
- FE 전체 구조와 데이터 흐름을 익히기 위함  

### 1-3) 채택 사유
- 팀원 모두가 각 페이지의 필수 기능들을 모두 구현하는 것을 최우선적으로 목표로 삼아, 기능 구현 난이도가 적당한 주제인 브런치를 채택
- 비교적 간단한 브런치를 통해 UI/UX 및 데이터 흐름을 체계적으로 학습

### 1-4) 프로젝트 기간
⏰ 2025.11.10 ~ 2025.11.24

### 1-5) 팀원 소개

| 이름 | 역할 | 담당 페이지 |
| --- | --- | --- |
| 김채희 | 팀장, PM | 로그인/회원가입 페이지, 내 서랍 페이지 |
| 박지섭 | 발표 | 글쓰기 페이지, 상세 페이지 |
| 방명규 | PL | 메인 페이지 |
| 김여경 | 서기 | 작가 페이지, 검색 페이지 |

<br>

## 2. 기술 스택 및 개발 환경

| 분류 | 툴 |
| --- | --- |
| **기술 스택** | <img src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white"> <img src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white"> <img src="https://img.shields.io/badge/TailwindCSS-06B6D4?logo=tailwindcss&logoColor=white"> <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white"> |
| **UI/UX** | <img src="https://img.shields.io/badge/Figma-F24E1E?logo=figma&logoColor=white"> |
| **개발 환경** | <img src="https://img.shields.io/badge/VSCode-007ACC?logo=visualstudiocode&logoColor=white"> <img src="https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white"> <img src="https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white"> <img src="https://img.shields.io/badge/Bruno-FF5A1F?logo=bruno&logoColor=white"> |
| **커뮤니케이션** | <img src="https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white"> <img src="https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white"> <img src="https://img.shields.io/badge/Discord-5865F2?logo=discord&logoColor=white"> <img src="https://img.shields.io/badge/Notion-000000?logo=notion&logoColor=white"> |
| **배포** | <img src="https://img.shields.io/badge/Netlify-00C7B7?logo=netlify&logoColor=white"> |


<br>

## 3. 협업 방식

### 3-1) 작업 분배 방식
- 특정 팀원에게 업무가 치우치지 않도록 기능을 균형 있게 분배

### 3-2) 소통 및 이슈 관리

<img src="https://github.com/user-attachments/assets/9d7ed996-e47f-4de4-8063-6b8bdd8ab172" width="700" />

- GitHub Projects(칸반보드)를 활용하여 **할 일 → 진행 중 → 완료** 흐름으로 상태 관리  
- 각 기능 개발을 시작하기 전에 Issue를 생성해서 할 일을 명확히 정의  
- Issue 내용:
  - 기능 요약
  - 상세 요구사항

#### 🏷️ Label 규칙
- `functional`: 새로운 기능 개발  
- `bug`: 버그 수정  
- `refactoring`: 코드 리팩토링  
- `ui/ux`: 스타일 및 UI 조정  
- `document`: 문서 작성  

#### 📜 PR 규칙
- 모든 기능은 **개별 브랜치 → develop → main 반영**
- PR에는 다음 내용을 포함
    - 어떤 기능을 추가/수정했는지
    - 버그 수정 내용
    - 마주했던 문제 상황 및 해결 방법
    - 질문사항
    - 관련 메인 이슈 번호
- 리뷰를 통해 충돌 되는 파일이 있는지 확인

<br>

## 4. 핵심 기능 요약

### 🔄 화면 흐름도
<img src="https://github.com/user-attachments/assets/cec54d92-df8e-415f-b402-eac8012978ba" width="700" />

---

### 🏡 홈 화면
- 요즘 뜨는 브런치  
- New 글  
- 오늘의 작가  
- TOP 구독 작가 표시  

<img src="https://github.com/user-attachments/assets/a350aad7-b379-4afa-b141-32a38452a777" width="300" />

---

### 🔐 로그인 및 회원가입
- 이메일 로그인  
- 회원가입 시 각각 유효성 검사에 맞게 입력  
- 자동 로그인 체크박스 기능

 <img src="https://github.com/user-attachments/assets/ca105502-1e7f-499a-a16b-1a9f5057be72" width="300" />

---

### 📄 상세 페이지
- 게시글 및 이미지 표시
- 작성자 정보 표시
- 좋아요 / 구독 기능  

 <img src="https://github.com/user-attachments/assets/63d97209-c6ea-4bc4-a87b-9a0fbeb40ef3" width="300" />

---

### 📝 글쓰기 페이지
- 이미지 업로드 기능
- 게시글 등록 기능  

 <img src="https://github.com/user-attachments/assets/e2cb04de-5f04-4790-a0f5-ac3ce13be6c5" width="700" />

---

### 👦🏻 내 서랍 페이지
- 사용자 프로필 표시
- 관심 작가 목록
- 최근 본 글 목록  
- 관심 글 목록  
- 사용자가 작성한 글 목록  
- 로그아웃 기능

 <img src="https://github.com/user-attachments/assets/864cf1fd-e150-44db-9d7b-cced61dbe954" width="300" /> 

---

### 🔎 검색 페이지
- 글 / 작가 검색 기능 

<img src="https://github.com/user-attachments/assets/ef2c1ddd-6c74-4799-8e58-9ab38bf21137" width="300" /> 

---

### 👨🏻‍🎨 작가 페이지
- 작가 정보 표시  
- 구독 기능 
- 작가가 작성한 글 목록  

<img src="https://github.com/user-attachments/assets/9d913e3b-3450-4fb6-acbc-349c94b910c3" width="300" /> 


<br>
<br>



## 📚 폴더 구조
```
├─ 📂 public
│  ├─ 📂 font
│  ├─ 📂 icon
│  └─ 📂 img
├─ 📂 src
│  ├─ 📂 assets
│  ├─ 📂 commons
│  ├─ 📂 pages
│  │  ├─ 📂 author
│  │  ├─ 📂 details
│  │  ├─ 📂 home
│  │  ├─ 📂 login
│  │  ├─ 📂 mypage
│  │  ├─ 📂 search
│  │  └─ 📂 write
│  ├─ 📂 styles
│  │  ├─ 📄 base.css
│  │  ├─ 📄 reset.css
│  │  └─ 📄 style.css
│  ├─ 📂 utils
│  ├─ 📄 axios.ts
│  ├─ 📄 types.ts
│  ├─ 📄 counter.ts
│  └─ 📄 main.ts
└─ 📄 index.html
```

<br>

## 5. 트러블 슈팅

| 이름 | 문제점 | 해결 방법 |
|------|--------|------------|
| 김채희 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | 최근 본 글은 서버 api가 없어 새로고침 하거나 다른 페이지로 이동 시 데이터가 사라지는 문제 발생. | 상세 페이지 열람 시 상세 페이지 정보를 로컬 스토리지에 저장 → 저장 된 정보를 꺼내 쓰는 방법으로 구현. |
| 박지섭 | 1. 크롬에서는 날짜와 연도가 제대로 변환이 되지만 아이폰에서는 제대로 렌더링 되지 않는 현상 발생.<br>2. 글쓰기 페이지에서 textarea 사용 시 텍스트만 넣을 수 있어 이미지가 렌더링 되지 않음. | 1. 브라우저에 상관없이 일정하게 동작하는 유틸 함수를 따로 만들어서 해결.<br>2. textarea 대신 div요소에 contenteditable 속성을 사용하여 이미지가 렌더링 되게함. |
| 방명규 | 홈 페이지의 게시글 미리보기 텍스트가 스타일이 깨져서 렌더링 되는 현상 발생. | 게시글에 br태그가 포함된 것을 제거하여 해결. |
| 김여경 | axios API 통신, TypeScript 타입 선언이 어려웠음 | 팀원들의 도움으로 코드 수정하며 부족한 부분 보완. |

<br>

## 📍 배포 주소

[👉 2조 브런치 배포 사이트 바로가기](https://instance02-brunch.netlify.app/)


<br>

## 6. 회고 및 느낀 점
- **잘된 점:** 모든 팀원들이 계획했던 기능 부분들을 모두 구현 완료
- **아쉬운 점:** Issue/PR/브랜치 네이밍 컨벤션이 완벽히 지켜지지 못함  
- **성장 경험:** 협업의 소통 중요성을 느꼈고, API 통신 및 전반적인 FE 구조 이해 향상
  
