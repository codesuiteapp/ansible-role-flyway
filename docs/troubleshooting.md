# Flyway 마이그레이션 문제 해결

## 예제 SQL 차단

이전 파일의 출처와 DB 이력을 대조하세요. 검사 통과를 위해 임의로 삭제하거나 이름을 바꾸지 않습니다.

## 클래스 로딩 실패

기존 Compose가 `/flyway/drivers`를 덮는지 확인하고 새 설정과 외부 JAR 버전을 대조합니다.

## SQL 오류

종료 코드가 실패로 전달됩니다. 기존 DB 상태와 이력을 확인한 뒤 복구 계획을 결정합니다. role 버전을 되돌려도 SQL은 복구되지 않습니다.

## codesuiteapp.user를 찾을 수 없음

플레이북 옆 `roles/codesuiteapp.user/tasks/main.yml`이 있는지 확인합니다. 디렉터리 이름을 저장소 이름과 혼동하지 마세요.

[README로 돌아가기](../README.md)
