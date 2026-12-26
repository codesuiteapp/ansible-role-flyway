# Ansible Role: Flyway

## Deployment notes

Migration execution is opt-in with `flyway_run_migrations: true`. Stop any legacy auto-restarting migration container separately before upgrading. Review historical backups and SQL against schema history. The role never installs the sample SQL and refuses execution if that filename exists. Keep a verified database backup. Reverting the role does not undo migrations.
