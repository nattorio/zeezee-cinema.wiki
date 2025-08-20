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
# 4. API 키 설정
## 1. API 키 설정
### [TMDB](https://www.themoviedb.org/) 회원가입
## 2. API 키 발급!
### env 파일에 REACT_APP_TMDB_API_KEY=your_api_key 추가
<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/225bdd68-b0dd-4d4d-a07f-96ddba059025" />

# 5. 이미지 로딩 실패
## 원인: 이미지 경로가 null이거나 잘못된 URL
### 해결방법:
javascriptconst getImageUrl = (path, size = 'w342') => {
  if (!path) return '/default-poster.jpg';
  return `https://image.tmdb.org/t/p/${size}${path}`;
};

## // 이미지 로드 에러 처리
<img 
  src={getImageUrl(movie.poster_path)}
  alt={movie.title}
  onError={(e) => {
    e.target.src = '/default-poster.jpg';
  }}
/>
