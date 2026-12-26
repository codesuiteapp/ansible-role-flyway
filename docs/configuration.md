# Flyway 마이그레이션 설정

[시작 가이드](getting-started.md)의 `site.yml`에서 `vars` 아래 값을 조정합니다. 서로 다른 서비스를 같은 호스트에 배포할 때는 이미지와 경로, 네트워크 변수를 role별로 분리하세요.

| 변수 | 기본값 또는 입력 조건 | 동작 |
| --- | --- | --- |
| `flyway_run_migrations` | false | true일 때만 기존 예제 파일을 검사한 뒤 migrate를 실행합니다. |
| `docker_compose_bin` | docker-compose | Compose v2 플러그인 환경에서는 docker compose로 설정합니다. |
| `flyway_home` / `flyway_data` | /app/flyway-docker / /data/flyway | 설정과 SQL 경로입니다. SQL은 /flyway/sql에 연결합니다. |
| `flyway_url` / `flyway_user` / `flyway_password` | 환경별 재정의 | JDBC URL과 전용 계정을 지정하고 암호는 Vault로 전달합니다. |
| `flyway_image` / `flyway_ver` | flyway/flyway / latest | 실제 적용 전에 검증한 태그로 고정합니다. |

[일회용 DB 마이그레이션](migration.md)에서 추가 설정을 확인합니다.

[기본 변수](../defaults/main.yml) · [Compose 템플릿](../templates/docker-compose.yml.j2)

[README로 돌아가기](../README.md)
