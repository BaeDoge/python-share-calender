# 팀 캘린더 (Team Calendar)

[English documentation](README.md) | **애플리케이션 UI:** 한국어

팀 일정, 업무 항목, 공용 TODO를 한 곳에서 관리하는 경량 내부 웹 애플리케이션입니다. FastAPI 기반으로 캘린더, 드래그 앤 드롭 칸반 보드, 관리자 조회 화면을 제공합니다.

![팀 캘린더 및 TODO 화면](https://raw.githubusercontent.com/BaeDoge/backup/main/261217_images_and_trouble/share-calender/main.png)

## 주요 기능

### 캘린더와 협업
- 월간 및 주간 캘린더 보기
- 공용 및 개인 일정 등록과 수정
- SR, CM, 회의, 휴가, 기타 일정 분류
- 운영 업무용 환경, 담당자, 티켓 정보 관리
- 일정 댓글과 파일 첨부
- 자연어 날짜 및 시간 파싱을 이용한 빠른 일정 등록

### 팀 TODO와 칸반
- 개인 및 공용 TODO, 마감일, 메모, 담당자, 상태 관리
- 대기, 진행 중, 보류, 완료, 휴지통 단계 간 드래그 앤 드롭
- 담당자별 보드, 업무 수정, 컬럼 내역 페이지네이션
- 완료 항목 이력과 소프트 삭제된 항목 복구

### 관리자 및 운영
- 사용자, 일정, TODO, 댓글, 첨부파일, 활동 로그 조회
- 소프트 삭제 및 지원 데이터 복구
- 로그 로테이션
- SQLite WAL 모드, 외래 키 제약, 기본 스키마 마이그레이션
- 서버 환경변수 `CALENDAR_ADMIN_TOKEN`으로 보호되는 관리자 API

![팀 캘린더 관리자 화면](https://raw.githubusercontent.com/BaeDoge/backup/main/261217_images_and_trouble/share-calender/admin.png)

## 아키텍처

![팀 캘린더 아키텍처](docs/diagrams/team-calendar-architecture.svg)

브라우저가 FastAPI에서 캘린더, 칸반, 관리자 페이지를 불러옵니다. 캘린더와 TODO API는 브라우저에서 생성한 사용자 ID를 사용하고, 관리자 API는 `X-Admin-Token` 요청 헤더로 별도의 관리자 토큰을 전달받습니다. 업무 데이터는 SQLite에, 첨부파일은 `data/uploads/`에 저장됩니다.

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| Backend | Python 3.11+, FastAPI, Pydantic |
| Database | SQLite, WAL 모드, 외래 키 |
| UI | 서버 렌더링 HTML, CSS, JavaScript |
| Runtime | uv, Uvicorn |
| 파일 업로드 | FastAPI multipart |

## 요구 사항

- Python 3.11 이상
- uv

## 설치 및 실행

```bash
git clone https://github.com/BaeDoge/python-share-calender.git
cd python-share-calender
uv sync
uv run uvicorn app.main:app --host 127.0.0.1 --port 8000
```

브라우저에서 http://127.0.0.1:8000 을 엽니다.

신뢰할 수 있는 내부 네트워크의 다른 기기에서 접근하려면 실행 호스트와 방화벽 정책을 환경에 맞게 설정하세요. 적절한 인증, 권한 관리, HTTPS 및 배포 보안 조치 없이 인터넷에 직접 공개하지 마세요.

## 관리자 토큰 설정

`/admin` 관리자 페이지에 접속하려면 **서버**에 `CALENDAR_ADMIN_TOKEN` 환경변수를 설정해야 합니다. 기본 토큰은 없으며, 관리자 암호를 소스 코드에 저장하지 않습니다.

### Windows PowerShell

Uvicorn을 실행하는 현재 터미널에서 설정합니다.

```powershell
$env:CALENDAR_ADMIN_TOKEN = "길고-무작위인-관리자-토큰"
uv run uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Windows 사용자 환경변수로 영구 등록하려면 `setx CALENDAR_ADMIN_TOKEN "길고-무작위인-관리자-토큰"`을 실행한 뒤 **새 터미널**을 열어 애플리케이션을 실행하세요.

### Windows 명령 프롬프트(CMD)

```bat
set CALENDAR_ADMIN_TOKEN=길고-무작위인-관리자-토큰
uv run uvicorn app.main:app --host 127.0.0.1 --port 8000
```

### Linux / macOS

```bash
export CALENDAR_ADMIN_TOKEN="길고-무작위인-관리자-토큰"
uv run uvicorn app.main:app --host 127.0.0.1 --port 8000
```

호스팅 환경에서는 서비스의 서버 측 환경변수 설정에 `CALENDAR_ADMIN_TOKEN`을 등록하고 재시작 또는 재배포하세요. 관리자 토큰을 프론트엔드 JavaScript, `NEXT_PUBLIC_*` 변수, Git에 커밋되는 설정 파일 또는 스크린샷에 포함하지 마세요. 길고 고유한 난수 값을 사용하고 노출이 의심되면 교체하세요.

서버 실행 후 http://127.0.0.1:8000/admin 에 접속해 토큰을 입력합니다. 관리자 화면은 입력한 토큰을 현재 브라우저 탭의 session storage에 보관하고 `X-Admin-Token` 헤더로 API에 전달합니다.

## 칸반 페이지 사용 방법

1. http://127.0.0.1:8000 메인 캘린더를 엽니다.
2. 안내에 따라 화면에 표시할 이름을 등록합니다. 브라우저의 local storage에 사용자 ID가 생성되어 저장됩니다.
3. 같은 브라우저와 동일한 접속 주소에서 **팀 칸반** 메뉴를 누르거나 http://127.0.0.1:8000/kanban 으로 이동합니다.

칸반 API는 메인 캘린더에서 생성한 사용자 ID를 필요로 합니다. 새 브라우저 프로필, 시크릿 창, 다른 호스트 또는 포트로 열면 local storage를 공유하지 않으므로 메인 페이지에서 먼저 사용자 등록을 진행해야 합니다. API 요청이 실패하면 로딩 문구만 남는 대신 화면에 오류 안내가 표시됩니다.

## 데이터 저장 및 백업

기본 실행 데이터는 `data/` 아래에 저장됩니다.

- `data/calendar.db`: SQLite 데이터베이스
- `data/uploads/`: 업로드된 첨부파일
- `logs/activity.log`: 로테이션되는 애플리케이션 로그

데이터베이스와 첨부파일 디렉터리를 함께 백업하세요. `CALENDAR_DATA_DIR`, `CALENDAR_LOG_DIR` 환경변수로 소스 코드 디렉터리 외부에 실행 데이터를 저장할 수 있습니다. 일정과 첨부파일에는 내부 정보가 포함될 수 있으므로 백업 접근 권한을 제한해야 합니다.

## 보안 및 사용 범위

현재 사용자 식별은 계정 기반 인증이 아니라 브라우저에서 생성한 ID와 접속 IP 기록을 사용합니다. 관리자 토큰은 관리자 API를 보호하지만, 나머지 애플리케이션에 완전한 사용자 인증이나 사용자별 권한 관리를 제공하지는 않습니다.

조직 전체 또는 외부 공개 전에는 정식 인증과 역할 기반 권한 관리, HTTPS, 안전한 비밀정보 관리, 요청 제한, 데이터 보존 정책, 검증된 백업 및 복구 절차를 추가해야 합니다.
