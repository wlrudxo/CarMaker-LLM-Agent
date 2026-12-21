# 작업 지침

[현재 상태](STATUS.md)에서 다음 작업을 확인하고 [구성](README.md#구성)에서 수정할 컴포넌트를 찾는다.

## 변경 범위

- 앱의 트리거 동작을 바꿀 때는 [조건 평가와 감시](v3/services/python-api/app/services/triggers.py), [실행과 취소](v3/services/python-api/app/services/trigger_executor.py), [제어 해제](v3/services/python-api/app/services/action_service.py)를 함께 확인한다. 감시 중지 뒤 대기 중이던 명령이 실행되거나 이전 작업이 새 감시 세션을 중단하지 않게 한다.
- API 형식이 바뀌면 [요청과 응답 스키마](v3/services/python-api/app/schemas/)와 [프런트엔드 상태 관리](v3/apps/frontend/src/lib/stores/)를 대조한다. 독립 실행 도구는 앱과 별도로 TCP 명령을 보내므로 공통 동작을 바꿀 때 두 구현을 확인한다.
- 검증은 바꾼 부분에 맞춰 [트리거 수명 주기](v3/services/python-api/tests/test_trigger_lifecycle.py), [화면 제어](v3/apps/frontend/tests/control-regressions.mjs), [Windows 실행](v3/scripts/tests/) 등에서 고른다. 정적 검토와 실제 실행 결과를 구분해 보고한다.

## 실행과 공개 범위

- 문서나 코드만 확인할 때는 앱을 띄우지 않는다. 실행이 필요하면 [실행과 연결](README.md#실행과-연결)을 따르고, 제어 명령을 보내기 전에 대상 시뮬레이션과 연결 주소를 확인한다.
- 이 저장소는 공개되어 있다. 인증 정보, 로컬 설정, 대화 DB, 시뮬레이션 원본과 라이선스가 필요한 파일은 커밋에서 제외한다. 게시 전 변경 목록과 diff에 개인 경로나 로그가 들어갔는지 확인한다.
- 실험 결과를 추가할 때는 코드 커밋, 환경과 모델 버전, 실행 명령, 입력 데이터 버전, 시드 사용 여부, 판정 조건과 실패 사례를 결과와 함께 기록한다. 공개 가능한 근거를 연결하고, 기존 사례의 수치나 판정을 새 실행 결과로 덮어쓰지 않는다.
