필수 Wiki 페이지 목록
# 1. 간략 프로젝트 소개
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
- **Build Tool**: Vite / Create React App

# 3. 네이밍 컨벤션

- 컴포넌트: PascalCase (ex: MovieCard)
- 파일명: PascalCase (ex: MovieCard.js)
- CSS 클래스: camelCase (ex: movieCard)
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
├── components/          # 재사용 가능한 컴포넌트
│   ├── common/         
│   │   ├── Button/     # 공통 버튼 컴포넌트
│   │   ├── Loading/    # 로딩 스피너
│   │   ├── Modal/      # 모달 컴포넌트
│   │   └── Header/     # 헤더 컴포넌트
│   ├── MovieCard/      # 영화 카드 컴포넌트
│   ├── MovieList/      # 영화 목록 컴포넌트
│   ├── SearchBar/      # 검색바 컴포넌트
│   └── FavoriteButton/ # 찜하기 버튼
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
│   ├── useDebounce.js # 검색 디바운싱 훅
│   └── useLocalStorage.js # 로컬스토리지 관리 훅
├── utils/              # 유틸리티 함수
│   ├── constants.js   # 상수 정의
│   ├── formatters.js  # 데이터 포맷팅 함수
│   └── validators.js  # 유효성 검사 함수
├── styles/             # 글로벌 스타일
│   └── globals.css    # 전역 스타일
└── assets/            # 정적 파일
    └── images/        # 이미지 파일들
```

# 5. API 키 설정
## 1. API 키 설정
### [TMDB](https://www.themoviedb.org/) 회원가입
## 2. API 키 발급!
### env 파일에 REACT_APP_TMDB_API_KEY=your_api_key 추가
<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/225bdd68-b0dd-4d4d-a07f-96ddba059025" />

# 6. 이미지 로딩 실패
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
# 7. Netlify 배포
### GitHub 연결
### Build settings:
  - Build command: npm run build
  - Publish directory: dist
### Environment variables 설정