# Flyway 마이그레이션 설치와 첫 실행

## 1. 실습 환경 준비

Linux 또는 WSL Ubuntu의 Bash에서 Git과 Python 3.12, venv를 사용합니다. SSH로 접속할 일회용 Linux VM에는 Python 3와 sudo 권한이 필요합니다. 실제 마이그레이션에는 VM의 Docker Engine과 Compose v2가 필요합니다.

첫 예제는 폐기 가능한 인메모리 H2용 파일만 준비합니다. 실제 DB 주소와 계정은 넣지 마세요. 실행 방법은 [마이그레이션 실습](migration.md)을 참고하세요.

[의존성](../meta/main.yml)에 따라 User role도 받습니다. 새 VM에서 계정과 그룹 rolelab, UID 23145가 사용 중이 아닌지 확인하세요. 기존 계정과 그룹을 사용하면 아래 예제에서 create_user를 false로 바꾸고 이름을 맞춥니다.

```bash
mkdir -p ~/role-labs/flyway/roles
cd ~/role-labs/flyway
python3 -m venv .venv
source .venv/bin/activate
python -m pip install 'ansible==9.13.0' requests
git clone https://github.com/codesuiteapp/ansible-role-flyway.git roles/codesuiteapp.flyway
git clone https://github.com/codesuiteapp/ansible-role-user.git roles/codesuiteapp.user
```

기존 작업 폴더를 쓰려면 위 복제 명령 대신 `ln -s /absolute/path/ansible-role-flyway roles/codesuiteapp.flyway`처럼 연결합니다. 아래 명령은 계속 실습 폴더에서 실행합니다.

## 2. 대상과 플레이북 지정

`inventory.ini`에 테스트 VM 한 대를 등록합니다. 문서용 주소와 SSH 사용자 이름을 바꾸세요.

```ini
[lab]
node1 ansible_host=192.0.2.10 ansible_user=ubuntu
```

`site.yml`에 다음 내용을 저장합니다.

```yaml
---
- name: Test ansible-role-flyway on an isolated host
  hosts: lab
  become: true
  vars:
    create_user: true
    adm_user: rolelab
    adm_group: rolelab
    adm_uid: 23145
    grant_passwordless_sudo: false
    flyway_run_migrations: false
    docker_compose_bin: "docker compose"
    flyway_url: "jdbc:h2:mem:fixture"
    flyway_user: sa
    flyway_password: "{{ vault_flyway_password }}"
  roles:
    - codesuiteapp.flyway
```

`ansible-vault create secrets.yml`을 실행하고 편집기에서 아래 예시 값을 새 실습용 암호로 교체합니다. 평문 파일과 Vault 해제 암호를 Git에 추가하지 마세요.

```yaml
vault_flyway_password: "<replace-with-lab-password>"
```

## 3. 대상 확인 후 적용

목록에 node1만 있고 ping 결과가 pong인지 확인합니다. 마지막 명령이 실제 VM을 변경합니다. sudo 암호가 필요하면 권한 상승 명령에 `-K`를 추가합니다.

```bash
ansible-playbook -i inventory.ini site.yml --syntax-check
ansible-playbook -i inventory.ini site.yml --list-hosts
ansible lab -i inventory.ini -m ansible.builtin.ping
ansible-playbook -i inventory.ini site.yml --limit node1 -e @secrets.yml --ask-vault-pass
```

## 4. 결과 확인

테스트 VM의 Bash에서 확인합니다.

```bash
sudo stat -c '%a %n' /app/flyway-docker/{.env,docker-compose.yml}
sudo docker compose --project-directory /app/flyway-docker config --quiet
sudo ls -1 /data/flyway
```

두 설정 파일 권한이 600이고 구문 검사 오류가 없어야 합니다. 새 환경의 SQL 폴더에는 예제 SQL이 없어야 합니다. 상시 실행 컨테이너는 필요하지 않습니다.

제어 머신에서 같은 적용 명령을 다시 실행해 `failed=0`과 `unreachable=0`을 확인합니다. 같은 입력에서 변경된 작업이 있으면 해당 경로와 이전 상태를 비교하세요.

[README로 돌아가기](../README.md)
