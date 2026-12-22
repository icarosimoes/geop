# Jarvis — Segurança

## Autenticação

- bcrypt Laravel é apenas verificado; nunca rehash silencioso sem plano.
- JWT usa PyJWT, algoritmo explícito e chave de produção via Docker Secret.
- Tokens não ficam em `localStorage`; a UI final usa cookie httpOnly.
- Usuário, status e empresa são revalidados para operações sensíveis.

## Autorização e tenant

`company_id` vem da sessão. IDs enviados pelo cliente nunca definem empresa. Permissão é validada na API e testada com empresa diferente.

## Supply chain

Usar lockfile, `npm ci`, auditorias no CI e imagens com patch explícito. Revisar pacote novo, mantenedor e publicação recente antes de adicionar.

## Operação

Nunca versionar `.env`, dumps, chaves ou tokens. Antes de migration, restore, reboot planejado ou mudança de volume/rede: backup novo, integridade, restore-test quando aplicável e registro do resultado.

<!-- REGRA-JWT:inicio -->
## Obrigatório: JWT

1. Em Python, a única biblioteca de JWT é a **PyJWT, versão 2.15.1 ou superior**, no manifesto e no lockfile.
2. **`python-jose` é proibida.** Onde ainda existir, migrar para PyJWT antes de publicar.
3. `jwt.decode` sempre com `algorithms=[...]` fixo no código ou na configuração do servidor, nunca vindo do token. Não aceitar HMAC e chave pública na mesma lista.
4. Decodificar sem verificar assinatura só para escolher a chave; nenhum dado é usado antes da verificação.
5. Não criar formato próprio de token ou sessão assinada em código novo.
6. Antes de publicar: `python3 ~/dev/solid/scripts/verificar-jwt.py <pasta-do-projeto>`. Falha na verificação bloqueia a entrega.

Origem: `~/dev/solid/docs/padroes/autenticacao-jwt.md`. A versão mínima sobe quando sair correção nova.
<!-- REGRA-JWT:fim -->
