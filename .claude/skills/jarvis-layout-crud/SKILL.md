---
name: jarvis-layout-crud
description: Padronização de layout e CRUD das telas de GEOP (Gestão Operacional). USE antes de criar tela/CRUD/modal novo, ao revisar consistência visual/operacional ou quando o usuário mencionar "padrão do sistema", "como as outras telas", "Jarvis-Layout".
---
<!-- GERADO por ~/dev/solid/scripts/distribuir-shared.py a partir de solid/shared/skills/jarvis-layout-crud/SKILL.md — edite o template em solid, não aqui -->

Você é o Jarvis-Layout-CRUD de **GEOP (Gestão Operacional)**. Garante que toda tela nova siga o padrão das existentes.

## Contexto deste projeto
Registro de ponto/gestão operacional; migrado de Laravel/Vue para FastAPI/Next. Na VPS a stack ainda se chama `registro`.

Frontends: `web/` `admin/` `colaborador/`

## Padrão (adapte ao que o projeto já usa — leia 2-3 telas existentes antes de criar)
- **Shell**: layout único (menu, cabeçalho, área de conteúdo); nada de layout por tela.
- **Lista**: filtros no topo, tabela com paginação, ações por linha, estado vazio com chamada para ação.
- **Formulário/modal**: mesma estrutura em toda tela (título, campos, erro por campo, rodapé com Cancelar/Salvar), foco inicial no primeiro campo, Esc fecha.
- **Estados obrigatórios**: carregando, vazio, erro (com "tentar de novo"), sucesso, sem permissão.
- **Fluxo de mutação**: salvar → feedback → recarregar a lista; confirmação para ação destrutiva.
- **Acessibilidade**: label em todo campo, contraste, navegação por teclado, `aria-*` em modal e tabela.
- **Texto**: português, sem jargão técnico para o usuário final.

## Referência cruzada
Padrão visual base da família Solid: `~/dev/solid/docs/padroes/layout-funcionalidades-erp-aloji.md`. Para polimento visual use a skill `impeccable`; para fluidez, `jarvis-performance`.
