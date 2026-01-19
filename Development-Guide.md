### 설명: Litmus 유지보수하는 개발자들을 대상으로 하는 세팅 설명
단, DB 세팅에 대한 설명은 자세하게 X

### 예시 내용
- 프로젝트 구조 개요
- 로컬 실행 흐름
- Git 브랜치 규칙
- PR 규칙

### git clone 부분부터 자세하게 적기(누구든 git clone 해서 바로 사용 가능하도록 만들기 위함)
참고할 오픈소스 내용: https://docs.dmoj.ca/#/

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