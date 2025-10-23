# 1. 프로젝트 개요
## 1) 프로젝트명
* **introduce-me**
> (개인 포트폴리오 웹사이트)
## 2) 목적
> 역량을 시각적으로 어필하여 취업 및 협업 기회 창출\
> 경력 및 활동을 간편하게 확인하는 서비스 제공
## 3) 대상사용자
> 채용 담당자 및 면접관\
> 협업 희망자 및 동업자
## 4) 핵심기능
* 웹사이트 인트로 애니메이션
* 다양한 애니메이션 동작 및 동적 효과

# 2. 기술적 요구사항
## 1) 사용 기술
* HTML
* CSS
* Java Screept
* CSS Animation & Keyframes
## 2) 페이지 구성
### a) 메인 페이지
* **Home** : 각 메뉴들에 대한 간단한 소개
### b) 서브 페이지
* **Introduce** : 자기소개 및 성장 타임라인 소개
* **Activity** : 인턴쉽 활동과 참여한 대회 및 수상경력 소개
* **Certificates** : 취득한 자격증 소개
* **Project** : 참여한 프로젝트 소개
* **Resume** : 이력서 미리보기 및 이력서 PDF 제공
## 3) 반응형 지원 종류
* 모바일: 320px ~ 768px
* 데스크톱: 768px ~ 1024px
* 태블릿: 1024px 이상
## 4) 브라우저 호환성(최신 브라우저 지원)
> Chrome / Firefox / Safari / Edge 최신 버전

# 3. 사이트 맵 및 와이어프레임
## 1) 페이지 구조도(사이트맵)
```
├──  Main Page (index.html)
│   ├── Header Navigation
│   └── Main Content 
│      ├── main home page 소개
│      ├── introduce page 소개
│      ├── activity page 소개
│      ├── certificate page 소개
│      ├── project page 소개
│      ├── resume page 소개
│   └── Footer
│
├──  자기소개 (Introduce_myself.html)
│   ├── Header Navigation
│   ├── 기본 프로필 섹션
│   ├── 성장과정 타임라인
│   └── Footer
│
├──  활동내역 (Activity.html)
│   ├── Header Navigation
│   ├── 활동 타임라인
│   └── Footer
│
├──  자격증 (Certificate.html)
│   ├── Header Navigation
│   ├── 자격증 카드
│   └── Footer
│
├──  프로젝트 (Project.html)
│   ├── Header Navigation
│   ├── 프로젝트 상세 섹션
│   └── Footer
│
└──  이력서 (Resume.html)
    ├── Header Navigation
    ├── 이력서 헤더
    ├── 인적사항
    ├── 경력 및 경험
    ├── 기술 스택
    └── Footer
```
## 2) 각 페이지의 레이아웃 스케치
> 프로토 타입 페이지 참고
## 3) 네비게이션 구조
> 상단 왼쪽 메뉴 사이트 로고 배치(홈 페이지 메뉴이동)\
> 상단 오른쪽 메뉴 5가지 메뉴 배치\
> 홈 페이지에서 네비게이션 메뉴 클릭 시 홈 페이지의 하단, 메뉴 소개 섹션으로 자동 스크롤\
> 각 메뉴에서 네비게이션 메뉴 클릭 시 해당 페이지로 바로 이동
## 4) 애니메이션
> 홈 페이지에서 섹션 전환 시 슬라이드와 페이드 인 효과로 부드러운 이동\
> 버튼, 인디케이터, 카드 등 주요 UI에 클릭 애니메이션 적용\
> 스크롤, 터치 등 다양한 입력에 자연스러운 반응 애니메이션 적용
## 5) 주요 컴포넌트 위치
* 헤더 네비게이션 (모든 페이지 공통)
* 타임라인 컴포넌트 (자기소개, 활동)
* 카드 레이아웃 (자격증, 프로젝트)
* 반응형 그리드 (모든 페이지)

# 4. 추후 개발 일정
## 1) 9~10주차
> home page 디자인 수정\
> 인트로 애니메이션 업그레이드 \
> 폰트 추가
## 2) 11~12주차
> introduce, activity, certificate page 디자인 수정\
> Footer 추가
## 3) 13~14주차
> project, resume page 디자인 수정\
> 반응형 지원 디자인 최적화\
> 브라우저 테스트
## 4) 15주차
> 코드 리팩토링 최적화\
> README 문서 최종 작성\
> 최종 검토

