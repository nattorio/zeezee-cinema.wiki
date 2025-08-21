# 1. 프로젝트 소개
##  Movie Explorer Project
### 프로젝트 개요
React와 Redux를 활용한 영화 정보 웹사이트입니다.
### 주요 기능
- 영화 목록 조회 및 검색
- 영화 상세 정보 확인
- 찜하기/관심 목록 관리
- 반응형 디자인
# 2. 기술 스택
- **Frontend**: React 19, Redux
- **Styling**: TailWind CSS
- **API**: TMDB API
- **Markup**: HTML5
- **Build Tool**: Vite / Create React App
- **SERVER** : Firebase auth , Netrify 
- **Design Patterns** 
  - Container-Presenter Pattern (pages/components 분리)
  - Atomic Design Pattern (재사용 컴포넌트 구조)
  - Custom Hook Pattern (로직 재사용)
  - Flux Pattern (Redux 상태 관리)
# 3. 네이밍 컨벤션

- 컴포넌트: PascalCase (ex: MovieCard)
- 파일명: PascalCase (ex: MovieCard.js)
- 상수: UPPER_CASE (ex: API_BASE_URL)

### **Development Guidelines (개발 가이드라인)**
```markdown
# 👨‍💻 Development Guidelines

## 코딩 컨벤션

### Git 커밋 메시지
feat: 새로운 기능 추가
fix: 버그 수정
docs: 문서 수정
style: 코드 formatting, 세미콜론 누락 등
refactor: 코드 리팩토링
test: 테스트 코드 추가
chore: 빌드 업무, 패키지 매니저 설정 등
```
# 4. 폴더 트리
📁 Project Structure
```
src
├── .env                # 환경설정 정보 깃 저장x
├── components/         # 재사용 가능한 컴포넌트
│   ├── common/         
│   │   ├── Loading/    # 로딩 스피너
│   │   ├── Modal/      # 모달 컴포넌트
│   │   └── Header/     # 헤더 컴포넌트
│   ├── MovieCard/      # 영화 카드 컴포넌트
│   ├── MovieList/      # 영화 목록 컴포넌트
│   ├── SearchBar/      # 검색바 컴포넌트
├── pages/              # 페이지 컴포넌트
│   ├── HomePage/       # 메인 페이지 (인기 영화)
│   └── MovieDetailPage/ # 영화 상세 페이지
├── store/              # Redux 관련
│   ├── slices/         
│   │   ├── moviesSlice.js    # 영화 데이터 관리
│   │   ├── favoritesSlice.js # 찜한 영화 관리
│   │   └── uiSlice.js        # UI 상태 관리
│   └── index.js        # 스토어 설정
├── services/           # API 호출 관련
│   ├── api.js         # API 기본 설정 (axios)
│   └── movieService.js # 영화 API 호출 함수들
├── hooks/              # 커스텀 훅
│   └── useDebounce.js # 검색 디바운싱 훅
├── utils/              # 유틸리티 함수
│   ├── constants.js   # 상수 정의
│   ├── formatters.js  # 데이터 포맷팅 함수
│   └── validators.js  # 유효성 검사 함수
├── styles/             # 글로벌 스타일
│   ├── globals.css           # @tailwind 지시문 + 커스텀 CSS
│   └── components.css        # @apply로 컴포넌트 스타일 (선택사항)
└── assets/            # 정적 파일
    └── images/        # 이미지 파일들
```

# 5. GIT전략 개요
## 1. 메인 브랜치들
### main 브랜치
- 목적: 프로덕션 배포용 브랜치
- 특징: 항상 배포 가능한 안정적인 상태 유지
- 보호 설정: Direct push 금지, PR을 통해서만 병합
- 자동 배포: Netlify과 연동하여 자동 배포
### develop 브랜치 (선택사항)
- 목적: 개발 중인 기능들의 통합 브랜치
- 사용 시기: 팀 프로젝트이거나 복잡한 기능 개발 시
- 특징: 다음 릴리즈를 위한 기능들이 모이는 곳
## 2. 기능 개발 브랜치들
### feature/기능명 브랜치
- 네이밍 규칙: feature/기능명 또는 feature/이슈번호-기능명
- 생성 기준: dev 브랜치에서 분기
- 병합 대상: dev 브랜치 (또는 develop)
- 삭제: 병합 후 즉시 삭제
## 3.Pull Request 가이드라인
### 템플릿
```markdown
## 📝 변경사항
- [ ] 새로운 기능 추가
- [ ] 버그 수정  
- [ ] 리팩토링
- [ ] 문서 업데이트
- [ ] 기타: ___________

작업 내용
 <!-- 구체적으로 무엇을 작업했는지 설명 -->

테스트 방법
 <!-- 어떻게 테스트했는지, 어떤 부분을 확인해야 하는지 -->

스크린샷 (UI 변경사항이 있는 경우)
 <!-- Before & After 스크린샷 -->
```
## 체크리스트
- [ ] 코드가 컨벤션을 따르고 있습니다
- [ ] 불필요한 console.log를 제거했습니다
- [ ] 반응형 디자인을 확인했습니다
- [ ] 기능이 정상 작동하는지 확인했습니다
- [ ] UI/UX가 일관성 있는지 확인
- [ ] 에러 처리가 적절한지 확인

# 6. API 키 설정
## 1. API 키 설정
### [TMDB](https://www.themoviedb.org/) 회원가입
## 2. API 키 발급!
### env 파일에 REACT_APP_TMDB_API_KEY=your_api_key 추가
<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/225bdd68-b0dd-4d4d-a07f-96ddba059025" />

# 7. 이미지 로딩 실패
## 원인: 이미지 경로가 null이거나 잘못된 URL
### 해결방법
javascriptconst getImageUrl = (path, size = 'w342') => {
  if (!path) return '/default-poster.jpg';
  return `https://image.tmdb.org/t/p/${size}${path}`;
};

### 이미지 로드 에러 처리
<img 
  src={getImageUrl(movie.poster_path)}
  alt={movie.title}
  onError={(e) => {
    e.target.src = '/default-poster.jpg';
  }}
/>
# 8. Netlify 배포
### GitHub 연결
### Build settings:
  - Build command: npm run build
  - Publish directory: dist
### Environment variables 설정