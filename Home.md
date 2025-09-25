## 깃허브란?

- 깃허브는 파일 공유 + 간단한 편집 기능 있는 사이트입니다.


## 깃(깃 배시)이란?

- 깃은 깃허브랑 자신 개인 컴퓨터랑 연결해서 파일 올리거나 다운받거나 하는 프로그램입니다.


## 파일 공유/다운 흐름

<img width="300" alt="Mermaid Chart - Create complex, visual diagrams with text  A smarter way of creating diagrams -2025-09-25-061750" src="https://github.com/user-attachments/assets/955874d3-b4f1-4b3b-9e62-e86f784903f8" />

- Fork/Sync fork/Pull Request는 자신의 깃허브 저장소에 있는 버튼으로 해주시면 되고
- Clone/Pull/Push는 깃 배시를 다운 받아서 명령어로 해주시면 됩니다.
- 깃 배시는 .git 파일이 있는 폴더에서 마우스 오른쪽 클릭 - Open Git Bash Here 로 여시면 됩니다.


## 깃 초기 환경설정

- 깃 배시를 처음 사용하시면 환경 설정을 해줘야 합니다.
- 깃 환경설정:
  ```
  git config --global user.name <자신 깃허브 id>
  ```
  ```
  git config --global user.email <자신 이메일>
  ```
  ```
  git config --local core.editor "code --wait"
  ```


## 깃 명령어

- Clone 명령어:
  ```
  git clone <개인 리포지토리 주소>
  ```
- Pull 명령어:
  ```
  git pull <개인 리포지토리 주소>
  ```
- Push 명령어(3단계):
  ```
  git add .
  ```
  ```
  git commit
  ```
  - 여기서 vs code 열리면 맨 윗줄에 보내고 싶은 메세지 입력 후 저장 그리고 닫기
  ```
  git push
  ```

## 우리의 사용 기술
- javascript 기반 React: 프론트
- ngrok: 로컬 서버 공개 서버로 만들어서 모바일 반응형 테스트
- Python
- FastAPI: api 생성
- SQLite: 개인 재무 정보 저장
### 1차 확장 시 추가 기술
- supabase: 로그인 정보 저장할 db
- pinecone: 정책 문서 저장할 RAG용 벡터 db
### 2차 확장 시 추가 기술
- react native: 앱 개발

### 협업 도구
- microsoft teams
- notion: 내수용
- github: 보여주기용

## 포지셔닝 맵(수정 필요)
<img width="500" alt="Mermaid Chart - Create complex, visual diagrams with text  A smarter way of creating diagrams -2025-09-25-080718" src="https://github.com/user-attachments/assets/61528d53-55bf-47c5-849b-ce14a9c238f8" />
