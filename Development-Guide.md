### 설명: Litmus 유지보수하는 개발자들을 대상으로 하는 세팅 설명
단, DB 세팅에 대한 설명은 자세하게 X

### 예시 내용
- 프로젝트 구조 개요
- 로컬 실행 흐름
- Git 브랜치 규칙
- PR 규칙

### git clone 부분부터 자세하게 적기(누구든 git clone 해서 바로 사용 가능하도록 만들기 위함)
참고할 오픈소스 내용: https://docs.dmoj.ca/#/

### 추가할 내용
- 코드별 의미 같이 적어주기
- 페이지를 보여줄 수 있는 기능이면 이미지 같이 삽입(보여주기 편하게)

---

# 개발자 가이드

## 1. Litmus 개발 시작을 위한 준비 과정(Fork 기반)
### (0) 사전 조건

- 본인의 GitHub 계정
- Git 설치 (git --version으로 확인)
- 메인 레포 주소: https://github.com/alps-jbnu/JBNU-Litmus

### (1) GitHub에서 메인 레포 Fork(최초 1회)
1. 메인 레포 접속 https://github.com/alps-jbnu/JBNU-Litmus
2. 우측 상단 Fork 버튼 클릭
3. 내 GitHub 계정으로 fork 생성
결과: 
```text
alps-jbnu/JBNU-Litmus        (메인)
내계정/JBNU-Litmus          (내 fork)
```

### (2) 내 Fork를 로컬로 Clone (최초 1회)
```bash
git clone https://github.com/<내계정>/JBNU-Litmus.git
cd JBNU-Litmus
```

### (3) Upstream(메인 레포) 등록 (최초 1회)
```bash
git remote add upstream https://github.com/alps-jbnu/JBNU-Litmus.git
git remote -v
```

- #### 정상 결과 예시: 
```bash
origin    https://github.com/내계정/JBNU-Litmus.git (fetch)
origin    https://github.com/내계정/JBNU-Litmus.git (push)
upstream  https://github.com/alps-jbnu/JBNU-Litmus.git (fetch)
upstream  https://github.com/alps-jbnu/JBNU-Litmus.git (push)
```

### (4) 최초 기준 브랜치 동기화 (최초 1회)
```bash
git fetch upstream
git checkout main
git merge upstream/develop
git push origin main
```
- #### 의미: 내 fork의 main을 메인 레포의 develop 기준으로 맞춤

### (5) "작업 시작 전" 동기화 루틴(매번)
```bash
git fetch upstream
git checkout main
git merge upstream/develop
git push origin main
```

## 2. 기능 개발 흐름

### (1) 기능 브랜치 생성
작업을 시작하기 전, 최신 상태로 동기화한 뒤 아래 규칙에 따라 feature 브랜치를 생성합니다.
- 브랜치 생성 기준: main
- 브랜치 이름 규칙
```bash
<githubID>/feature-기능명
```

예시:
```bash
git checkout -b jeong-gu/feature-about
```

### (2) 개발 및 커밋
기능 구현 또는 수정 작업을 진행한 후, 변경 사항을 커밋합니다.
```bash
git add .
git commit -m "feat: xxx"
```
- 커밋 메시지는 변경 내용을 명확히 드러내도록 작성합니다.
- 한 기능 단위로 커밋하는 것을 권장합니다.

- 카테고리:
```text
   - `feat`: 새로운 기능 추가
   - `fix`: 버그 수정
   - `docs`: 문서 변경
   - `style`: 코드 스타일 변경 (포맷팅, 들여쓰기 등)
   - `refactor`: 코드 리팩토링
   - `test`: 테스트 추가 또는 수정
   - `perf`: 성능 개선
   - `chore`: 빌드 프로세스 또는 보조 도구 변경
```

### (3) 내 Fork로 push
작업이 완료되면, 생성한 feature 브랜치를 **내 fork 저장소(origin)**로 push합니다.
```bash
git push -u origin <githubID>/feature-기능명
```
예시:
```bash
git push -u origin jeong-gu/feature-about
```

### (4) Pull Request(PR) 생성
PUll Request는 **GitHub 웹 페이지**에서 생성합니다.
PR 생성 시 설정은 다음과 같습니다.
- **Base repository(변경사항을 최종적으로 합칠 대상 저장소)**: upstream 레포 (메인 레포)
- **Base branch(변경사항이 들어갈 대상 브랜치)**: develop(**PR시 반드시 develop으로** 보내야합니다. main 브랜치 X)
- **Compare repository(내가 작업한 코드가 있는 저장소)**: 내 fork 레포
- **Compare branch(내가 실제로 작업한 브랜치)**: <githubID>/feature-기능명
해당 PR은 승인자 1명 이상의 승인이 있어야 merge 가능합니다. 승인은 관리자 권한을 가진 사람이 진행합니다.

### (5) (PR 이후) 내 Fork의 main 최신화
PR이 merge 되었거나, 다음 작업을 시작하기 전에는 내 fork의 main 브랜치를 메인 레포 기준으로 다시 맞춥니다.
```bash
git fetch upstream
git checkout main
git merge upstream/develop
git push origin main
```

이 과정을 통해:
- 내 fork
- 내 로컬 main
을 항상 메인 레포의 최신 develop 상태로 유지할 수 있습니다.(매번 동기화)

#### 요약 흐름
```text
동기화 → feature 브랜치 생성 → 개발 → 커밋
→ 내 fork로 push → PR 생성 → 승인/merge
→ main 최신화
```