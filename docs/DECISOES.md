# Decisões de arquitetura

Cada decisão com o motivo e o preço.

## 1. Flask com *application factory* e um único blueprint

**Motivo:** testes com instâncias isoladas e configuração por ambiente.
**Preço:** o arquivo de rotas cresceu muito.

## 2. SQLite, com a porta aberta para Postgres

**Motivo:** nenhum serviço para instalar durante o desenvolvimento, e para poucas pessoas ele também basta no servidor. A troca para Postgres acontece por uma variável de ambiente.
**Preço:** as mudanças de schema precisam funcionar nos dois bancos, e a cópia de segurança fica por minha conta.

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

**Motivo:** o custo cresce com o número de arquivos, e consultar um ativo por vez repete a leitura. As linhas são escolhidas pelo CNPJ antes de o arquivo ser interpretado. Numa medição local com 11 anos de balanços (dezembro de 2026), um ativo sozinho caiu de cerca de 38 para 8 segundos, e um lote de 9, de 40 para menos de 10.
**Preço:** a leitura ainda acontece dentro da requisição, e o atalho depende de o CNPJ ser a primeira coluna. Se isso mudar, o app volta a ler tudo.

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

## 14. App instalável e rede privada para usar no celular

**Motivo:** usar no iPhone sem mensalidade e com os dados continuando no meu computador. Um app de loja pediria taxa anual à Apple.
**Preço:** não há modo offline. No começo o computador precisava ficar ligado, o que a decisão 18 resolveu.

## 15. Um tema claro só, com as cores em variáveis

**Motivo:** manter as cores num lugar, trocar a paleta sem caçar valores e ter um único conjunto para checar contraste. Cheguei a testar o modo escuro e preferi ficar só com o claro.
**Preço:** quem usa o aparelho no escuro vê um app claro à noite.

## 16. Recuperar senha por link no e-mail, sem atalho para o dono

**Motivo:** quem esquece a senha precisa de um caminho que não dependa de mim. Um botão do dono para gerar o link de outra pessoa daria acesso aos dados dela.
**Preço:** depende de e-mail configurado e de um endereço fixo no ambiente. Sem isso, o administrador troca a senha por um script no servidor.

## 17. O nome vem do meu sobrenome

**Motivo:** é curto, fica bom em serifa e não tinha app de finanças com esse nome na App Store. Este repositório é uma vitrine do meu trabalho, então um nome ligado a mim combina com ele.
**Preço:** o meu nome vai junto com um produto que guarda finanças de outras pessoas. Se um dia o app crescer sem mim, um nome neutro facilitaria separar produto e pessoa. O registro de marca ainda não foi consultado.

## 18. Servidor próprio, fechado por rede privada

**Motivo:** outra pessoa usar o app sem depender do meu computador, sem abrir o app para a internet.
**Preço:** mensalidade, atualização manual por um script, cada convidado precisa instalar o Tailscale, e os dados passam a ficar fora do Brasil.

## 19. Registro de uso sem conteúdo financeiro

**Motivo:** saber onde o app falha sem olhar o dinheiro de ninguém. Todo campo é um código de lista fechada; o único texto livre é o comentário que a pessoa escolhe escrever.
**Preço:** sei que uma importação falhou e o tipo do erro, mas não qual arquivo era.

## 20. Histórico antigo como exemplo, sem virar lançamento

**Motivo:** recuperar o que o app tinha aprendido sem trazer de volta os dados apagados de propósito. As linhas ensinam a classificação e não aparecem em lista, total nem gráfico.
**Preço:** mais uma tabela com descrições e valores, que precisa ser apagada junto ao zerar os dados ou excluir a conta.

## 21. Dividir só com quem tem grupo ou convite

**Motivo:** o nome digitado criava um contato novo a cada grafia. Escolhendo numa lista, a despesa cai na pessoa certa.
**Preço:** para dividir com alguém de fora da lista é preciso criar o grupo antes, e na importação isso significa sair da tela sem confirmar.

## 22. Envio pelo celular com chave só de entrada, sem lançar nada

**Motivo:** o Atalho da Apple não tem a sessão do app. Uma chave que só entrega arquivo limita o estrago se ela vazar, e a conferência antes de lançar continua valendo.
**Preço:** é uma entrada sem login a mais para proteger, e o arquivo fica no servidor até ser importado.

## 23. Importação pela metade salva sozinha, no servidor

**Motivo:** um botão "salvar" só ajuda quem lembra de tocar, e guardar no celular não permitiria terminar no computador.
**Preço:** lançamentos ainda não confirmados passam a ficar no banco de dados por alguns dias.

## 24. Juntar cadastros só quando a pessoa pede

**Motivo:** nomes iguais não garantem que seja a mesma pessoa, e a junção muda o histórico.
**Preço:** enquanto ninguém toca no aviso, o saldo continua dividido.

## Segurança

- Login e cadastro por convite, com limite de tentativas.
- Proteção CSRF em toda requisição que altera dados.
- Política de conteúdo restritiva e cabeçalhos de segurança.
- Cookies `HttpOnly`, `SameSite=Lax` e, em produção, `Secure`.
- O envio pelo Atalho usa uma chave por pessoa, guardada só como hash, com limite de tentativas. O que chega espera confirmação e é apagado em 7 dias.
- Uma importação não confirmada fica guardada por até 7 dias, visível só para a própria conta, e some junto com o arquivo.
- Arquivo enviado é apagado depois da importação. Guardar um arquivo que o app não soube ler só acontece com autorização explícita.
- Consentimento versionado e exclusão de conta.
- Recuperação de senha por link de uso único (1 hora), com o token guardado só como hash. A troca encerra as outras sessões.
- Trocar a senha dentro da conta pede a senha atual, tem limite de tentativas e encerra as sessões dos outros aparelhos.
- PDF com senha: a senha é usada na leitura e não é guardada.
- Registro de uso sem valores nem descrições, apagado em 90 dias ou junto com a conta.
