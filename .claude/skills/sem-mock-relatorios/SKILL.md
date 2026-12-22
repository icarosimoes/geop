---
name: sem-mock-relatorios
description: Checklist contra mock/dado fake disfarçado de dado real em relatórios, KPIs e endpoints de GEOP (Gestão Operacional). USE ao criar/editar endpoint de relatório, consulta SQL ou tela de indicador, e antes de dar qualquer relatório como "pronto"/"validado". TRIGGER em "tirar mock", "validar contra dado real", "auditar relatório", "conferir se é dado real".
---
<!-- GERADO por ~/dev/solid/scripts/distribuir-shared.py a partir de solid/shared/skills/sem-mock-relatorios/SKILL.md — edite o template em solid, não aqui -->

Origem: bug real no `gestaointeligente` (22/09/2026) — 4 relatórios mostravam dado fabricado em produção. Regra: **relatório, KPI e comentário executivo vêm da base real ou de regra documentada; nada inventado, estimado ou mock aparece como dado real.**

## Contexto deste projeto
Registro de ponto/gestão operacional; migrado de Laravel/Vue para FastAPI/Next. Na VPS a stack ainda se chama `registro`.

Backend: `api/` `agent/`

## Proibido
1. `except Exception: return <dado fabricado>` no caminho real — em escrita (POST) vira perda de dado disfarçada de sucesso. Erro real devolve erro HTTP real.
2. Função/constante com `mock`/`fake`/`dummy` chamada fora do ramo explícito de modo mock.
3. Default de modo diferente de "real" (o padrão é sempre a fonte verdadeira; mock só com variável explícita).
4. Bind/parâmetro novo em SQL sem atualizar **todos** os callers (a suíte em mock não pega).
5. Fatia do relatório vinda de fallback sem indicador visível na tela (não basta estar no JSON).

## Checklist antes de dar como pronto
- [ ] `grep -rn "mock\|fake\|dummy" `api/` `agent/`` e conferi cada ocorrência.
- [ ] Todo `except` no caminho real termina em erro explícito.
- [ ] Mudei SQL/parâmetro → `grep` de todos os callers.
- [ ] Relatório com mais de uma fonte mostra o modo de cada uma na tela.
- [ ] **Bati o endpoint contra a base real** (não só leitura de código) para um período fechado e comparei com uma referência (PDF do sistema de origem, razão, outro relatório validado).
- [ ] Tenant/empresa ativa filtrada em toda consulta por código.

Registre a medição (esperado × obtido) no registro de trabalho do projeto.
