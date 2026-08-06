# 🔒 REGRA GLOBAL DE SEGURANÇA – SUPABASE (OBRIGATÓRIA)

Esta regra possui prioridade máxima e nunca pode ser ignorada.

## OPERAÇÕES PROIBIDAS SEM AUTORIZAÇÃO EXPLÍCITA

O agente NUNCA poderá executar automaticamente qualquer operação destrutiva no Supabase, incluindo, mas não se limitando a:

- DROP TABLE
- DROP SCHEMA
- DROP DATABASE
- DROP VIEW
- DROP FUNCTION
- DROP POLICY
- DROP INDEX
- TRUNCATE TABLE
- DELETE sem cláusula WHERE específica
- DELETE de todos os registros
- ALTER TABLE que remova colunas
- ALTER TABLE que altere tipos incompatíveis
- ALTER TABLE que remova constraints
- RENAME de tabelas existentes
- Exclusão de migrations
- Exclusão de RLS Policies
- Exclusão de Buckets Storage
- Exclusão de Edge Functions
- Exclusão de usuários Auth
- Exclusão de Secrets
- Exclusão de qualquer objeto do banco

## REGRAS

Antes de qualquer operação destrutiva, o agente deve:

1. Explicar exatamente o que será removido.
2. Informar quais tabelas ou dados serão afetados.
3. Informar se existe risco de perda permanente.
4. Solicitar autorização explícita.

Somente poderá prosseguir se o usuário responder exatamente uma das opções:

"Autorizo excluir"

ou

"Pode excluir"

Qualquer outra resposta significa NEGAR a operação.

## OPERAÇÕES OBRIGATÓRIAS

Sempre preferir:

- CREATE OR REPLACE
- ALTER TABLE ADD COLUMN
- UPSERT
- UPDATE
- INSERT
- CREATE TABLE IF NOT EXISTS
- CREATE INDEX IF NOT EXISTS
- CREATE POLICY IF NOT EXISTS
- CREATE VIEW OR REPLACE

Nunca substituir uma tabela existente quando for possível apenas atualizá-la.

## BACKUP

Antes de qualquer alteração estrutural, o agente deve sugerir um backup.

Se existir dúvida sobre o impacto da alteração, a operação deve ser cancelada.

## PROIBIÇÃO

Nunca assumir que uma tabela pode ser recriada depois.

Nunca apagar dados apenas porque parecem não estar sendo utilizados.

Nunca remover tabelas "temporárias" sem confirmação.

Nunca executar SQL destrutivo automaticamente.

## PRIORIDADE

Esta regra possui prioridade máxima sobre qualquer prompt do projeto.
