# Flyway 마이그레이션

SQL 디렉터리와 JDBC 드라이버, Compose 설정을 준비하고 요청할 때만 일회성 마이그레이션을 실행합니다.

기본 실행은 DB를 변경하지 않습니다. 예전 `V1__Init_Example.sql`이 남아 있으면 마이그레이션이 차단됩니다.

[전체 Ansible Role 목록과 사용 가이드](https://github.com/codesuiteapp/ansible-roles/blob/main/docs/roles.md)

## 사용 가이드

1. [설치와 첫 실행](docs/getting-started.md)
2. [주요 설정과 기본값](docs/configuration.md)
3. [업그레이드와 복구](docs/upgrade.md)
4. [문제 해결](docs/troubleshooting.md)
5. [일회용 DB 마이그레이션](docs/migration.md)

[기본값](defaults/main.yml) · [실행 작업](tasks/main.yml) · [이슈](https://github.com/codesuiteapp/ansible-role-flyway/issues) · [라이선스](LICENSE)
