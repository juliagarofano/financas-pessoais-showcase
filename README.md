# Garo

[Read in English](README.en.md)

Garo, antes chamado de Finanças Pessoais, é um app web que junta extratos e faturas de banco e corretora, divide despesas entre pessoas e acompanha a saúde de uma carteira voltada a renda passiva. Começou para uma pessoa só e ganhou cadastro por convite.

Este repositório conta como ele foi construído. O código fica em um repositório privado.

Não escrevi o código. Conduzi a construção com o Claude Code: defini o que o app faz, as regras de negócio, o nome e a identidade visual, e decidi o que testar e o que ficava de fora.

![Painel com receitas, despesas, saldo e gastos por categoria](docs/imagens/painel.png)

*Todas as imagens usam um banco de demonstração. Nomes, ativos e valores são inventados.*

## Por que existe

Para cuidar das minhas finanças, eu usava pelo menos quatro apps. Precisava acompanhar gastos, ter uma visão completa de cartões e conta corrente, ver meus investimentos e receber sugestões, e dividir despesas com parceiros. Este projeto junta essas necessidades em um lugar.

## O que ele faz

- **Importa arquivos reais** (CSV, XLSX e PDF), identifica banco e tipo pelo conteúdo, remove duplicatas e avisa quais meses estão faltando. Prints de extrato e de fatura são lidos por IA.
- **Categoriza** com regras por palavra-chave e com o histórico de quem usa.
- **Divide despesas** por pessoa ou grupo, importa o Splitwise e cruza o mesmo gasto entre duas contas conectadas.
- **Mostra o mês** em um painel, com uma análise opcional por IA (Gemini ou Claude).
- **Acompanha investimentos**: carteira, proventos, câmbio e um score de 0 a 100 para a renda de ações e FIIs, com dados abertos da CVM.
- **Sugere onde aportar** a partir de regras definidas pela própria pessoa e projeta a renda com juros compostos.
- **Abre no iPhone** como app, pela tela de início, com barra de abas embaixo e um botão para lançar um gasto. Acessa o computador por uma rede privada (Tailscale).
- **Recupera a senha** por um link de uso único enviado ao e-mail, e permite trocá-la dentro da conta.

## O que ele não faz

Não recomenda compra nem venda. Não pede senha de banco. Não tem cadastro aberto.

## Telas

| Divisão de despesas | Carteira |
|---|---|
| ![Saldos por pessoa](docs/imagens/divisao.png) | ![Evolução patrimonial e alocação](docs/imagens/carteira.png) |

| Proventos | Score de ações |
|---|---|
| ![Proventos recebidos por mês](docs/imagens/proventos.png) | ![Ranking com score, confiança e alertas](docs/imagens/score.png) |

## Como é feito e quem fez o quê

O Claude Code escreveu o código; eu decidi o que construir e conferi o resultado com testes e com o app aberto. A pilha é Flask e SQLAlchemy no backend, SQLite no computador e Postgres em produção. O frontend é HTML, CSS e JavaScript sem framework, com Chart.js nos gráficos. Os PDFs são lidos com pdfplumber e as planilhas com pandas.

Em números, na versão de dezembro de 2026:

| | |
|---|---|
| Regras de negócio documentadas | 88 |
| Verificações na suíte de testes | 1.373, todas passando |
| Módulos Python | 28 |
| Commits entre 14/07 e 11/12/2026 | 89, dos quais 83 com o Claude como coautor |

O histórico começa com o app já funcionando, então os números de commits não contam o início.

## Leia mais

- [Jornada](docs/JORNADA.md): o que foi construído, em que ordem
- [Aprendizados](docs/APRENDIZADOS.md): o que deu errado e o que ficou disso
- [Decisões de arquitetura](docs/DECISOES.md): por que cada escolha, e o preço dela

## Status

Uso pessoal e por convite. Preparado para hospedagem no Render com Postgres.

Quer conversar sobre o projeto? Me chame no [LinkedIn](https://www.linkedin.com/in/julia-garofano-dos-santos-021b15a5/).
