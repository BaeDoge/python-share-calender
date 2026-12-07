# 팀 캘린더 (Team Calendar)

팀 일정, 할 일, 업무 항목과 관련 문서를 함께 관리하기 위한 경량 내부 웹 애플리케이션입니다.

- **영문 문서:** [README.md](README.md)
- **애플리케이션 UI:** 한국어
- **기술 구성:** Python, FastAPI, SQLite, Jinja2, HTML, CSS, JavaScript

## 주요 기능

### 캘린더와 일정
- 월간 및 주간 캘린더 보기
- 공용 또는 개인 일정 등록 및 수정
- SR, CM, 회의, 휴가, 기타 일정 분류
- 업무 일정에 환경, 담당자, 티켓 정보 추가
- 일정 댓글 및 파일 첨부

### 할 일과 업무 관리
- 개인 및 공용 할 일
- 마감일, 우선순위, 담당자, 메모, 상태 관리
- 칸반 형태의 업무 현황 및 목록 페이지
- 일상 업무를 위한 검색과 필터

### 관리 기능
- 사용자 및 일정 관리
- 활동 이력과 삭제 항목 확인
- 지원되는 삭제 데이터 복구

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| Backend | Python, FastAPI |
| Database | SQLite |
| Templates | Jinja2 |
| Runtime | uv, Uvicorn |
| Frontend | HTML, CSS, JavaScript |

## 로컬 실행

**필요 환경:** Python 3.11 이상, uv

```bash
git clone https://github.com/BaeDoge/python-share-calender.git
cd python-share-calender
uv sync
uv run uvicorn app.main:app --host 127.0.0.1 --port 8000
```

브라우저에서 http://127.0.0.1:8000 을 엽니다.

신뢰할 수 있는 내부 네트워크의 다른 기기에서 접근하려면 실행 호스트와 네트워크 정책을 환경에 맞게 설정하세요. 추가 보안 조치 없이 인터넷에 공개하지 마세요.

## 데이터 저장

SQLite 데이터베이스, 첨부파일 및 관련 실행 데이터는 프로젝트의 `data/` 디렉터리에 저장됩니다. 해당 디렉터리를 정기적으로 백업하고 접근 권한을 제한하세요.

## 보안 및 사용 범위

현재 사용자 식별은 완전한 계정 기반 인증이 아니라 브라우저에서 생성한 식별자와 연결 IP 정보를 사용합니다. 신뢰할 수 있는 내부 환경을 대상으로 합니다. 공개 환경이나 조직 전체에 배포하려면 인증, 권한 관리, HTTPS, 백업 및 데이터 보존 정책을 추가해야 합니다.
