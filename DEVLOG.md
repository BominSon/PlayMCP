# write-post 설치 및 사용 탐색 - 개발 로그

AI 코딩 도구와 함께 진행한 작업 기록입니다.

---

## 2026-05-29 (Day 1)

### 1. write-post 도구 발견 및 설치 방법 문의

```
https://github.com/daht-mad/write-post
이걸 사용하고싶은데 어떻게 설치하면됨?
```

**Claude Code 작업:**
- GitHub 저장소(daht-mad/write-post) 내용 분석
- write-post가 AI 코딩 세션을 자동 파싱해 케이스 스터디 아티클로 만드는 CLI 도구임을 파악
- Mac/Linux 설치 명령어 안내: `curl -fsSL .../install_mac.sh | bash`
- Windows PowerShell 설치 명령어 안내

---

### 2. Claude Code 웹 환경에서 자동 설치 진행

```
응 (설치해줘)
```

**Claude Code 작업:**
- `curl` 명령으로 설치 스크립트 실행 시도
- 웹(비대화형) 환경이라 설치 선택지가 기본값으로 처리되는 문제 발생
- 스크립트 내부 구조 분석 → `SKILL.md` 파일을 `~/.claude/skills/write-post/`에 설치하는 방식임을 확인
- 수동으로 디렉토리 생성 후 `SKILL.md` 파일 직접 다운로드하여 설치 완료
- 설치 위치: `~/.claude/skills/write-post/SKILL.md` (전역 설치)

---

### 3. /write-post 직접 실행해보기

```
/write-post 여기서
```

**Claude Code 작업:**
- 현재 프로젝트(`/home/user/PlayMCP`)의 Claude Code 세션 스캔
- `~/.claude/projects/-home-user-PlayMCP/` 경로에서 15개 JSONL 세션 파일 발견
- 오늘(2026-05-29) 하루치 세션만 존재 확인
- 저장소가 빈 상태(커밋 없음) 확인

---

### 4. 로컬 vs 웹 환경 차이 파악

```
이건 클로드코드 설치된 로컬 터미널만 가능?
```

**Claude Code 작업:**
- write-post가 `~/.claude/projects/` 로컬 경로에서 세션을 읽는 구조임을 설명
- 웹 환경(claude.ai/code)은 매번 새 컨테이너로 시작 → 이전 세션 파일 없음
- 맥 로컬에서 사용하는 방법 정리:
  1. 포스팅할 프로젝트 폴더로 이동
  2. write-post 설치 (처음 한 번)
  3. `claude` 실행 후 `/write-post` 입력

---

### 5. 로컬 Claude Code 로그인 문제 해결 탐색

```
⎿  Please run /login · API Error: 401 Invalid authentication credentials
```

**Claude Code 작업:**
- 로컬 터미널에서 `claude` 명령어 재실행 시 발생한 인증 오류 확인
- 해결 방법 안내: `claude /login`, `claude logout && claude login`, 설정 파일 초기화
- 원인 파악: 웹 Claude Code 안에서 `claude` CLI를 또 실행하면 인증 충돌 발생

---

## 커밋 히스토리

(커밋 없음 — 탐색 및 설치 세션)

---

## 기술 스택

- **AI 도구**: Claude Code (claude.ai/code, 웹 환경)
- **설치 도구**: write-post (daht-mad/write-post)
- **환경**: Linux (원격 컨테이너)

---

## 주요 활동

1. **write-post 발견 및 설치**
   - GitHub에서 AI 세션 자동 기록 도구 발견
   - 웹 환경에서 수동 설치 방법으로 성공적으로 설치
2. **도구 한계 파악**
   - 웹 환경에서는 과거 세션 기록 접근 불가
   - 로컬 Claude Code 설치가 필요함을 확인
