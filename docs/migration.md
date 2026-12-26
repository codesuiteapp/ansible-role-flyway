# 일회용 DB 마이그레이션

## 1. 실습 대상 격리

[시작 가이드](getting-started.md)에서 파일 준비를 마친 뒤 진행합니다. 이 예제는 매번 새로 생성되는 H2 메모리 DB를 사용합니다. 기존 SQL이 없는 폐기용 VM에서만 실행하세요. 운영 데이터의 재실행 시험으로 해석하지 마세요.

## 2. SQL과 드라이버 확인

대상 VM의 `/data/flyway`가 사용 중이 아닌지 확인하고 새 파일 `V1__fixture.sql`에 다음 SQL을 저장합니다.

```sql
CREATE TABLE fixture (id INT PRIMARY KEY);
```

마이그레이션 SQL은 컨테이너의 `/flyway/sql`에 연결됩니다. 이미지 내장 드라이버는 유지하고 저장소의 외부 JAR은 별도 경로에서 읽습니다.

## 3. 이번 적용에서만 실행

제어 머신의 실습 디렉터리에서 실행합니다. `site.yml`의 URL이 `jdbc:h2:mem:fixture`인지 먼저 확인합니다.

```bash
ansible-playbook -i inventory.ini site.yml --limit node1 -e @secrets.yml --ask-vault-pass -e flyway_run_migrations=true
```

정상 종료하면 일회용 컨테이너가 제거됩니다. 실행이 실패하면 플레이가 실패해야 합니다. SQL 실행 작업은 로그에서 입력값을 숨기므로 진단할 때도 실제 암호를 출력하지 마세요.

## 4. 기존 환경으로 전환하기 전

- 기존 컨테이너의 자동 재시작 여부, DB 백업과 스키마 이력, 적용 대상 SQL의 버전과 체크섬을 대조합니다.
- 예전 `V1__Init_Example.sql`이 발견되면 이력을 검토하기 전에는 실행하지 않습니다. 파일을 지우거나 이력 테이블을 수정해 검사를 우회하지 않습니다.
- 실제 DB는 테스트 복제본에서 먼저 검증합니다. 실행 옵션은 평소에 끄고 실패 시 DB별 복구 절차를 따릅니다.

[README로 돌아가기](../README.md)
