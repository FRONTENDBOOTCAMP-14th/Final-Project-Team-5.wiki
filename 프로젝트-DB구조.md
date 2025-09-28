# 🛢 프로젝트 DB구조

## 프로젝트 Database 테이블

<div align="center"><img width="900" height="600" alt="supabase-schema-ldienmsbfilcckzrsbwu" src="https://github.com/user-attachments/assets/74931a11-6746-4446-bcf6-63e46d51512b" /></div>

### 🔑계정
- 아이디
- 이름
- 비밀번호
- 닉네임
- 프로필 사진
- 성별
- 선호 키워드
- 생성일자
- 프로필 설명(*'나를 소개합니다.'*)

### 📝게시글
- 게시글 관리번호
- 생성일자
- 아이디 <외래키>
- 이미지
- 작성내용
- 키워드 (*착장을 나타내는 해시태그*)

### 🔖북마크
- 아이디 <외래키>
- 게시글 관리번호 <외래키>