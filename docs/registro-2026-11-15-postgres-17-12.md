---
tipo: registro
status: vivo
resumo: "Postgres de GEOP (registro) atualizado para 17.12 em 15/11/2026 (CVEs de 12/11/2026), com dump antes."
tags: [infra, postgres, seguranca]
---
# Postgres 17.11 → 17.12 (15/11/2026)

**Por quê:** lançamento de segurança do PostgreSQL de 12/11/2026 (CVEs de nota alta em plpgsql/FDW/dblink, `pg_restore`/`pg_dump` e RLS; fonte: postgresql.org/support/security — conferir os números nas notas da versão). Só versão menor: sem migração de dados.

**O que foi feito (VPS principal, serviço `registro_db`):**
- Dump verificado antes: `/root/backups-pg/registro_db-antes-17.12-20261115.dump` (`pg_dump -Fc`, conferido com `pg_restore -l`).
- Troca da imagem **por digest** (`docker service update --image`), `stop-first`, `CHECKPOINT` antes; cerca de 1 minuto fora do ar.
- Depois: `postgres --version` = 17.12, consulta ao banco OK, serviços dependentes sem erro nos logs (erros de DNS do banco só durante a troca).

**Rollback:** `docker service update --image postgres@sha256:266d3c257594e195b309ae9d1805e54c788f1d7b375f56bf6c367aac6c917e7b registro_db` (versão 17.11; mesmo formato de dados). Se houver dano de dados: `pg_restore` do dump acima.

**Imagem nova:** `sha256:a77aa70e641402a21411b92b721c58d10f23b50ae5fdd2333efd22d166e1e5f7`.

**Backup:** continua o serviço `registro_backup` (mais o dump manual acima).

**Não testado:** fluxo de uso do aplicativo (só saúde do banco e logs dos serviços).

Plano completo, inventário dos outros bancos e backups: `~/dev/solid/docs/seguranca/PLANO-ATUALIZACAO-POSTGRES-2026-11-15.md`.
