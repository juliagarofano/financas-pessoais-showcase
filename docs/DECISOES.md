# Decisões de arquitetura

Cada decisão com o motivo e o preço.

## 1. Flask com *application factory* e um único blueprint

**Motivo:** testes com instâncias isoladas e configuração por ambiente.
**Preço:** o arquivo de rotas cresceu muito.

## 2. SQLite no computador, Postgres em produção

**Motivo:** nenhum serviço para instalar durante o desenvolvimento, e a troca acontece por uma variável de ambiente.
**Preço:** as mudanças de schema precisam funcionar nos dois bancos.

## 3. Fundamentos de ações pelos Dados Abertos da CVM

**Motivo:** fonte oficial e gratuita. A alternativa era um plano pago de API ou raspagem de páginas.
**Preço:** arquivos grandes, primeira busca lenta e leitura apenas dos balanços anuais.

## 4. Do código da ação à empresa pelo nome oficial

**Motivo:** nunca adivinhar o CNPJ. O nome vem de uma API de cotações e é comparado com o cadastro da CVM, com uma lista de exceções conferidas à mão.
**Preço:** depende de um serviço externo e a comparação pode precisar de ajuste.

## 5. APIs externas só pelo backend

**Motivo:** a política de segurança do navegador aceita conexões apenas com o próprio app, chaves não chegam ao frontend e o cache fica em um lugar.
**Preço:** mais rotas e um salto a mais.

## 6. Indicador ausente sai do score

**Motivo:** não punir um ativo por uma métrica que não existe para ele.
**Preço:** é preciso ler nota e confiança juntas.

## 7. Ler cada arquivo da CVM uma vez para a carteira toda

**Motivo:** o custo cresce com o número de arquivos, e consultar um ativo por vez repete a leitura. Numa medição local com 11 anos de balanços (novembro de 2026), 9 ativos juntos levaram de 16 a 20 segundos, e um ativo sozinho, de 40 a 43.
**Preço:** a leitura ainda acontece dentro da requisição, e a busca de um ativo ainda não usa o caminho em lote.

## 8. Provedor de IA escolhido por variável de ambiente

**Motivo:** funcionar com Gemini ou Claude, e sem nenhum dos dois o resto do app continua.
**Preço:** dois SDKs, com diferenças de comportamento. Os recursos de IA enviam dados ao provedor: o resumo do mês na análise e a imagem na leitura de prints.

## 9. Migração de schema leve, sem Alembic

**Motivo:** adicionar colunas na inicialização bastava para um app pessoal. O código foi depois ajustado para funcionar também no Postgres.
**Preço:** renomear ou mudar o tipo de uma coluna exige trabalho manual.

## 10. Frontend sem framework

**Motivo:** nenhuma etapa de build e compatibilidade direta com a proibição de JavaScript embutido na página.
**Preço:** sem componentes, e a manutenção pesa conforme as telas crescem.

## 11. Cache da CVM fora da pasta sincronizada

**Motivo:** cerca de 130 MB de arquivos não precisam ir para a nuvem pessoal.
**Preço:** em produção é preciso apontar um disco persistente, ou o download se repete a cada reinício.

## 12. Um único registro para despesas divididas

**Motivo:** havia duas estruturas guardando o mesmo gasto. Uma divisão entre duas pessoas virou um grupo de dois.
**Preço:** migração dos dados existentes, com conferência de fechamento antes de aplicar.

## 13. Cópia por conta em vez de registro compartilhado

**Motivo:** manter o isolamento entre usuários e deixar a exclusão de conta sem ambiguidade sobre o dono de cada linha. Aceitar a conexão é o consentimento.
**Preço:** edições e remoções precisam ser propagadas para a cópia.

## Segurança

- Login e cadastro por convite, com limite de tentativas.
- Proteção CSRF em toda requisição que altera dados.
- Política de conteúdo restritiva e cabeçalhos de segurança.
- Cookies `HttpOnly`, `SameSite=Lax` e, em produção, `Secure`.
- Arquivo enviado é apagado depois da importação. Guardar um arquivo que o app não soube ler só acontece com autorização explícita.
- Consentimento versionado e exclusão de conta.
