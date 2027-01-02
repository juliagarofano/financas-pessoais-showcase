# Jornada

As datas vêm do histórico do git, que começa em 14/07/2026 com um app que já importava arquivos, mostrava um painel e acompanhava investimentos.

Antes de começar a construir, pesquisei os apps que já existiam e os gráficos que eles mostravam.

## 1. Fazer os arquivos baterem (14 a 17/07)

**Problema.** Fatura em PDF com duas colunas, compras internacionais em formato próprio e estornos escritos de duas maneiras.

**O que quebrou.** O leitor supunha que a coluna da direita começava sempre no mesmo ponto da página. O banco a desloca entre uma página e outra, e linhas inteiras sumiam: 19 lançamentos em uma única fatura.

**O que ficou.** O divisor de colunas passou a ser detectado página a página. Depois da correção dos estornos, as 22 faturas que declaram um total passaram a fechar com diferença zero.

No mesmo período entraram a importação do Splitwise e o controle de empréstimos parcelados entre pessoas.

## 2. Grupos, produção e renda passiva (20 a 22/07)

- Divisão em grupo, com simplificação de quem paga quem.
- Preparação para Postgres e produção.
- Score próprio para fundos imobiliários. Rodar o score de ações em um FII dava nota baixa por falta de dado, já que fundo não tem lucro nem dívida/EBITDA.
- Preço médio reconstruído a partir da movimentação exportada da B3.
- Indicadores de retorno sobre os proventos.

## 3. De uma pessoa para várias (23 a 26/07)

**Problema.** O app tinha sido pensado com espaço para vários usuários, mas parte das tabelas não tinha dono.

**O diagnóstico.** Um documento de produto e uma spec técnica listaram as lacunas. Uma delas: a análise mensal feita por IA era gravada sem filtrar por usuário, então duas pessoas disputariam o mesmo registro.

**O que ficou.** Cadastro por convite, isolamento por usuário coberto por testes, consentimento versionado e exclusão de conta que apaga os dados.

## 4. Mais fontes (06 a 09/08)

- Extrato de cartão benefício lido a partir de foto, porque o app da operadora não exporta arquivo.
- Novos formatos de relatório da B3.
- Complemento da carteira com o relatório da corretora, para fundos que a B3 não custodia.
- Registro das linhas do Splitwise já importadas, para elas não voltarem como pendentes.

## 5. Reescrever a divisão (10 a 14/08)

**Problema.** O saldo do app não batia com o do Splitwise.

**O que aconteceu.** A primeira explicação apontava um acerto de grupo "vazando" para o saldo entre duas pessoas. Ao investigar o banco, apareceu outra coisa: cada gasto de grupo era gravado duas vezes, e o suposto vazamento era o que quitava a segunda cópia. A diferença para o Splitwise vinha de despesas que faltavam.

**O que ficou.** Um único registro de divisão, em que "duas pessoas" é um grupo de dois. Depois vieram a despesa provisória (lançada antes de a fatura fechar e casada com ela depois) e a conexão entre duas contas, em que o gasto lançado por uma aparece para a outra.

Em 14/08 o app também passou a reconhecer banco e tipo de arquivo pelo conteúdo, sem exigir um nome padronizado.

## 6. Onde pôr o próximo dinheiro (25/09)

- Convite por e-mail.
- "Onde aportar": score mínimo, preço-teto e peso-alvo escolhidos por quem usa, mais a projeção com juros compostos.
- Correção na leitura dos dados da CVM: empresas que chamam o pagamento de dividendos por outro nome ficavam sem quase todos os indicadores.
- Triagem de ativos novos, rodando em segundo plano.

## 7. Mais anos de dividendos (30/11)

**Problema.** Com oito anos de balanços, o pilar Consistência do score não passava de 60 em 100.

**O que mudou.** O app passou a ler 11 anos, e o teto do pilar foi para 85. No caminho apareceu outro erro: o crescimento "de 5 anos" usava todos os anos lidos, e o dividendo médio, seis. Agora os dois olham 5.

**O que o teste mostrou.** Em 9 empresas, o pilar subiu só 5 pontos, porque nenhuma tinha passado os últimos 10 anos sem reduzir o valor pago. A correção dos indicadores de 5 anos pesou mais: num cálculo aproximado, a nota final variou de 2,9 pontos para baixo a 6,6 para cima.

**O preço.** Numa medição local, a leitura ficou entre 25% e 40% mais demorada.

## 8. A leitura que demorava (01/12)

**Problema.** Buscar um ativo na CVM chegava a levar perto de 40 segundos.

**A primeira explicação estava errada.** Duas medições feitas em momentos diferentes sugeriam que um ativo sozinho demorava bem mais que nove juntos. Alternando as duas na mesma sessão, o tempo era igual. O custo estava em interpretar milhões de linhas de empresas que ninguém tinha pedido.

**O que mudou.** O app escolhe as linhas pelo CNPJ antes de interpretar o arquivo. Na mesma máquina, um ativo caiu de cerca de 38 para 8 segundos, e um lote de nove, de 40 para menos de 10.

**A conferência.** As leituras nova e antiga foram comparadas em 116 arquivos, com 6,1 milhões de linhas, sem nenhuma diferença. O resultado final também foi igual para 1.035 companhias.

## 9. O app no iPhone (03/12)

**Problema.** Eu queria usar o app no celular, e ele só rodava no meu computador.

**O que escolhi.** Um app instalável pela tela de início, sem passar pela App Store: custo zero e pouco esforço. Para chegar ao computador de fora, o Tailscale, uma rede privada entre os meus aparelhos.

**O que quebrou.** Numa tela de 375 px, o Dashboard ocupava 474 px e vazava para o lado. A janela de categorias cortava botões.

**O que ficou.** Ícone próprio no iPhone, telas ajustadas e o app configurado para iniciar quando entro no Windows. Antes de liberar o acesso, desliguei o modo debug e liguei o login.

**O preço.** O computador precisa estar ligado, sem suspender, e não há modo offline. Comparei opções de hospedagem para não depender dele, mas ainda não adotei nenhuma.

## 10. Cara própria para o app (10 a 11/12)

**Problema.** O app tinha a paleta de um projeto de teste: azul vivo, verde-água e um botão de IA com degradê roxo. Eu não suporto roxo, e queria usar o app no iPhone como app, não como site.

**Como decidi.** Antes de mexer no código, respondi perguntas sobre como quero me sentir ao abrir o app: segura, inteligente, confiante, e com vontade de voltar. Não queria me sentir burra, perdida nem triste. Mandei prints de apps que uso (academia, leitura, saúde). O que me atraiu neles foi a organização em cards, mais que a cor. Comparei propostas de paleta em telas de mentira, antes de tocar no app. O azul que tentei para o modo escuro ficou com cara de "azul bebê", então escureci. No fim decidi tirar o modo escuro: o app fica sempre claro, mesmo com o aparelho no escuro.

**O que ficou.** Azul-marinho para ação, verde para receita, terracota para despesa e dourado só para saldo e metas. Títulos com serifa. As 80 cores soltas do CSS viraram variáveis num bloco só, e os gráficos leem as mesmas variáveis. Medi o contraste: o texto passa de 4,5:1 e as cores de gráfico, de 3:1. Um teste novo falha se o roxo voltar.

**O que errei.** Pintei o gráfico de proventos de dourado. Ficou estranho: barras grandes numa cor que eu queria guardar para detalhes pequenos. Voltou ao verde das receitas.

**No iPhone.** Barra de abas embaixo (Início, Painel, Investir e Mais), botão "+ Lançar" que leva direto ao formulário e resumo do mês em cards menores. Conferi no tamanho de 375 px, sem rolagem para o lado.

## 11. Esqueci a senha (11/12)

**Problema.** Fui entrar no app e não lembrava a senha. O app não tinha como recuperar, e a senha só existe no banco como hash, então ninguém consegue lê-la.

**Primeiro conserto.** Um script que roda no terminal do servidor e troca a senha. Ela é digitada na hora, sem passar por argumento nem por variável de ambiente.

**Para quem usa o app.** Um link por e-mail, de uso único, que vale uma hora. Quatro decisões:
- O banco guarda só o hash do token. Quem lesse o banco não conseguiria usar um link pendente.
- A resposta é a mesma exista ou não conta com aquele e-mail.
- O link usa o endereço fixado na configuração, não o que vem na requisição, porque esse pode ser forjado para levar a pessoa a outro site.
- Trocar a senha encerra as sessões abertas em outros aparelhos. Efeito colateral: todo mundo entra de novo uma vez.

**O que não fiz.** Um botão para o dono gerar o link da senha de outra pessoa. Ele daria acesso à conta e aos dados dela, e quebraria o isolamento entre usuários. Sem e-mail configurado, o administrador roda o script.

**Teste.** 25 verificações novas, incluindo a sessão antiga sendo derrubada e o link com endereço forjado sendo recusado.

## 12. Um nome para o app (11/12)

**Problema.** O app se chamava "Finanças Pessoais", que descreve a categoria e não o produto. Com a identidade nova, eu queria um nome curto que ficasse bom em serifa ao lado do ícone.

**Como decidi.** Fiz uma lista de palavras que lembram base e rumo, como Lastro, Prumo, Pilar e Esteio, e conferi cada uma.

**O que errei.** A primeira checagem foi uma busca na web, que disse que não havia app de finanças chamado Prumo. Fui à App Store e achei dois. A busca na web não lê o conteúdo das lojas de aplicativos. Passei a conferir lá, no lugar onde as pessoas realmente procuram.

**O que escolhi.** Garo, do meu sobrenome. É curto, fica bom em serifa e, na App Store, só apareceram apps de gatos. O preço é que o meu nome vai junto com um produto que guarda finanças de outras pessoas. Ainda não consultei a Google Play nem o registro de marcas do INPI.

**O que mudou no app.** O topo e as telas de entrada ganharam uma marca com o ícone das barras e o nome em serifa, no lugar do emoji. O nome também mudou sob o ícone do iPhone, nos títulos das páginas e nos e-mails de convite e de senha. O nome da pasta e do repositório continua o antigo, para não quebrar caminhos configurados. As imagens deste repositório foram refeitas com o app novo.

**O teste do teste.** Desfiz o nome de propósito em oito pontos, para ver se os testes reclamavam. Sete quebras derrubaram algum teste. A oitava passou sem falha: o e-mail de convite sem remetente nunca era conferido. Corrigi o teste e quebrei o convite de novo, nas quatro frases, e agora cada uma falha.

## 13. Usar o app do zero (11/12)

**Problema.** Os 1.339 testes passavam, mas todos rodam sobre um banco já preparado. Eu queria saber como o app se comporta para quem chega pela primeira vez.

**Como testei.** Subi uma cópia com banco vazio, login e proteção CSRF ligados, como em produção, e fiz o caminho de quem usa: criar a conta pelo primeiro acesso, errar a senha, lançar uma receita e uma despesa, dividir um gasto, importar um extrato fictício duas vezes, abrir as seis abas de investimentos, convidar uma segunda conta, tentar ler e alterar os dados da primeira a partir dela, excluir a segunda e abrir tudo em 375 px.

**O que passou.** Toda tentativa da segunda conta de ler ou mexer nos dados da primeira voltou 404 ou 403. Excluir a conta não deixou nenhuma linha nas 25 tabelas que têm dono. O segundo envio do mesmo extrato marcou as três linhas como duplicadas, e o login passou a responder 429 depois de poucas tentativas erradas.

**O que achei.** Três problemas reais e quatro menores. Os reais:
- Numa instalação nova, a pessoa que representa o dono nas divisões se chamava "Usuário Padrão", e o nome aparecia nos saldos de grupo. Os testes não viam, porque o início do arquivo de testes renomeia essa pessoa na mão.
- Não dava para trocar a senha estando logada.
- "Esqueci minha senha" sem e-mail configurado mandava pedir ao proprietário, e o proprietário não tinha como fazer isso pela tela.

**O que mudou.** A pessoa titular passou a ter o nome digitado no primeiro acesso. A tela Conta ganhou a troca de senha, que pede a senha atual, tem limite de tentativas e derruba as sessões dos outros aparelhos. A tela "Esqueci" agora avisa logo que não há e-mail e diz como o proprietário redefine pelo script. Escrevi 19 verificações novas e, de novo, quebrei cada correção de propósito: nas nove quebras, algum teste falhou. Cometi um erro no caminho: usei no CSS uma variável de cor que não existia, e o teste de identidade visual avisou.

**Os quatro itens menores.** Corrigi depois, num segundo passo:
- O texto de ajuda do "Valor a dividir" agora diz o que acontece nos dois casos. Com o campo preenchido, só essa fatia vai 50/50 e o resto fica comigo. Vazio, vale o que estiver em "Minha parte".
- O cadastro e o primeiro acesso devolvem nome e e-mail depois de um erro. A senha não volta, e a caixa da política de privacidade também fica desmarcada de propósito, para o aceite ser explícito a cada envio.
- As colunas da prévia da importação ficaram mais largas. Quando falta espaço, a tabela rola para o lado em vez de cortar os campos.
- A página de convite inválido passou a se chamar "Convite inválido".

Foram 12 verificações novas e, de novo, quebrei cada correção de propósito. Uma das nove quebras passou: eu tinha testado só que a tabela da prévia tinha uma largura mínima, não qual era o valor. Troquei o valor por zero e nenhum teste reclamou. Reforcei o teste para olhar o número e a quebra passou a falhar. Depois conferi tudo no navegador, em 1280, 900, 870 e 800 px, e a conferência ainda me fez mudar o desenho da ajuda da divisão: no primeiro formato o texto comprido desalinhava os campos, então ele foi para uma linha própria.

**O botão do proprietário.** Sobrou um desencontro que notei só lendo o código: o proprietário via o botão "Excluir minha conta", digitava a senha e só então o app recusava. A regra é intencional, porque sem o dono o app fica sem ninguém para gerenciar convites. O defeito era a tela. Agora o dono vê um aviso com o motivo no lugar do botão, e as contas convidadas continuam com ele. Foram 3 verificações novas, e as três quebras de propósito (o dono volta a ver o botão, o convidado perde o botão, o aviso perde o motivo) derrubaram algum teste. O custo dessa regra continua: o dono não tem como apagar os próprios dados pela tela.

**O que continua sem cobertura.** Um iPhone de verdade, o envio real de e-mail, PDF e foto de fatura, a importação do Splitwise e a leitura da CVM com dados reais.

## 14. Olhar para a frente (11 a 14/12)

**Problema.** O app contava bem o que já tinha acontecido e não dizia nada sobre o que vinha.

**Como decidi.** Baixei dois apps de finanças brasileiros e percorri cada um do primeiro acesso até a tela de assinatura. Comparei com o que o meu já fazia, direto no código, e montei um backlog em ordem de valor e custo. Os gráficos novos eu aprovei em desenho antes de existirem no app.

**O que ficou.** Gráficos mais simples, com paleta suave. Um gráfico do que mudou de um mês para o outro e outro do ritmo de gasto. Parcelas futuras deduzidas pelo "03/10" de cada compra, contas que se repetem confirmadas uma a uma e a previsão de três meses em três camadas: certo, provável e estimado. Só o estimado tem margem.

**Uma correção de rumo.** Pensei em esconder um gráfico que sobrava na tela. Preferi deixá-lo opcional, para quem usa escolher.

## 15. Privacidade na tela e começar do zero (16 e 17/12)

- Botão que oculta os valores, para abrir o app perto de outras pessoas.
- PDF com senha: a tela pede a senha, usa e descarta.
- Apagar os próprios dados. Eu queria testar a divisão a dois começando do zero. O app faz uma cópia do banco antes.
- Um resumo do mês logo depois dos primeiros arquivos, com as causas mais comuns para um número que não bate.

## 16. Um tour no lugar de um cartão (22/12)

**Problema.** O primeiro uso era um cartão parado no topo, e só na primeira tela.

**O que escolhi.** Balões que passam de um item a outro, em seis telas, na primeira visita de cada pessoa, com opção de pular.

**O que quebrou.** No tamanho de um celular, o último balão da importação ficava atrás da barra de baixo.

## 17. Sair do meu computador (22 a 30/12)

**Problema.** Para outra pessoa usar o app, o meu computador precisava ficar ligado.

**O que escolhi.** Um servidor pequeno na AWS, fechado para a internet e acessível só pela rede privada, com cópia diária do banco. Fiquei na região de Ohio porque saía mais barata que a de São Paulo. O preço é a distância: da minha rede, cada ida e volta leva cerca de 150 ms, contra cerca de 20 ms até São Paulo.

**O que precisou mudar junto.** A política de privacidade prometia que excluir a conta apagava tudo na hora, e o servidor guarda cópias por 14 dias. Também não dizia que os dados ficam fora do Brasil. Reescrevi antes de convidar mais gente.

## 18. Saber o que acontece sem perguntar (30 e 31/12)

**Problema.** A primeira pessoa convidada começou a usar, e eu não ia ficar sabendo do que ela não comentasse.

**Como decidi.** Um botão de feedback no menu depende de a pessoa lembrar. Escolhi o app anotar o que acontece e, às vezes, perguntar com um toque: "Os valores bateram?" depois de importar, ou "Deu erro. Me avisar?" quando algo falha. No máximo uma pergunta por semana. Valores, descrições e nomes de arquivo ficam fora do registro, que é apagado em 90 dias.

**O que o código novo revelou.** A troca de senha guardava na sessão uma referência que apontava para si mesma. Não aparecia porque nada lia o usuário logo depois. Quando o registro passou a ler, um teste estourou.

## 19. Duas pessoas usando de verdade (31/12)

**Problema.** No primeiro uso a dois, pelo iPhone, quatro coisas travaram. O grupo de duas pessoas era criado e não aparecia. Quem recebia uma despesa via o saldo e uma lista vazia. Quem aceitava o convite ficava com o mesmo contato duas vezes. E o formulário de nova dívida não rolava até o botão de salvar.

**Por que passou.** Os testes conferiam que a cópia da despesa era criada na outra conta, e ela era. Nenhum conferia o que a tela listava do outro lado.

**O que mudou.** A lista mostra tudo o que conta no saldo. Quem aceita o convite escolhe qual contato da própria lista é quem convidou. O grupo de dois aparece, e o que se lança nele passa para a outra conta. Os formulários altos rolam. Conferi com duas contas inventadas, em uma tela do tamanho de um iPhone.

## 20. Os botões que eu não tinha visto (31/12)

**Problema.** Os prints do iPhone mostravam botões sem estilo, na tela "Mais" e na Divisão.

**O que escolhi.** Em vez de corrigir só esses, pedi a revisão de todos. Os botões das telas foram medidos no navegador: seis não tinham estilo nenhum, o "Escolher arquivo" aparecia no padrão do navegador e a maioria usava uma fonte diferente do resto do app.

**O que mais entrou.** O link do convite passou a aparecer na hora em que o grupo de duas pessoas é criado, com o botão de compartilhar do iPhone. A tela dizia "convite enviado" sem que nada tivesse sido enviado.

## 21. Ler a descrição inteira (31/12)

**Problema.** Na importação de um extrato de conta corrente, poucas despesas vinham classificadas certo, a descrição aparecia cortada no iPhone e o valor vinha sem separador de milhar. O app comparava só a primeira palavra, então todo "PIX TRANSF" ou "DÉBITO AUTOMÁTICO" contava como o mesmo lugar.

**O que pedi.** Comparar pela descrição inteira, porque o que separa um lançamento do outro vem depois do começo. E usar a cópia feita antes de zerar os dados para o app reaprender.

**O que a medição mostrou.** Classificando cada mês do histórico só com o que veio antes, os acertos foram de 67,7% para 68,5% e os erros de 7,2% para 6,2%. No cartão, nos seis meses mais recentes, os acertos foram de 58,1% para 63,9%. Na conta corrente, o acerto caiu um pouco (71,5% para 70,1%) e o erro também (8,1% para 7,2%). Só com palavras-chave, sem histórico, o acerto fica perto de 40%: o que mais pesa é o app ter o histórico.

**O que mais mudou.** O histórico antigo entra por um arquivo e serve só de exemplo. As sugestões aparecem como "de → para" e nada muda até confirmar. A importação virou um cartão por lançamento, com a descrição inteira e o valor como 9.458,62. A tela foi conferida no navegador, no tamanho de um iPhone e com dados inventados; no aparelho ainda falta.

## 22. Escolher a pessoa em vez de digitar (02/01)

**Problema.** Na hora de dividir, o nome da pessoa era um campo aberto. Um nome escrito de outro jeito virava outro contato, e a despesa podia não chegar à conta da outra pessoa.

**O que pedi.** Mostrar só quem já tem grupo ou convite comigo, para escolher, e usar os nomes de rateio do Splitwise, que acho mais fáceis.

**O que mudou.** Os quatro lugares onde se divide (lançamento novo, gasto já lançado, importação e despesa provisória) passaram a usar a mesma peça. Cada opção já diz quanto a outra pessoa te deve, com o nome dela. Porcentagem e valor exato ficam em "Mais opções". As telas foram conferidas no navegador, com dados inventados; no aparelho ainda falta.

## 23. Mandar o extrato direto do app do banco (02/01)

**Problema.** O app do banco oferece salvar ou compartilhar o extrato, e o Garo, que é um app web, não aparece nessa lista no iPhone. Era salvar o arquivo, abrir o Garo e procurar o arquivo de novo.

**O que pedi.** Conseguir incluir o Garo direto a partir do app do banco.

**O que mudou.** Um Atalho da Apple entrega o arquivo ao servidor com uma chave própria de cada pessoa. A chave só serve para enviar. O arquivo espera na tela Importar e nada é lançado sem conferência; se não for importado, é apagado em 7 dias. Depois montei o atalho no meu iPhone e o extrato chegou direto do app do banco. No uso, pedi que o atalho também abrisse o Garo depois do envio, para não sobrar um passo manual.

## 24. Continuar uma importação parada no meio (02/01)

**Problema.** Precisei parar no meio de uma importação. As categorias, descrições e divisões que eu tinha ajustado só existiam na tela aberta, e o iPhone recarrega o app quando quer.

**O que pedi.** Poder salvar a importação e continuar depois.

**O que mudou.** O app salva sozinho enquanto a pessoa ajusta, e a tela Importar oferece continuar ou descartar. Vale por 7 dias, também em outro aparelho, e o que entrou no app nesse meio tempo volta desmarcado para não duplicar. Foi testado no navegador em tamanho de celular, e o aviso de importação pela metade apareceu no meu iPhone.

## 25. Duas fichas para a mesma pessoa (02/01)

**Problema.** No celular, o saldo mostrava um valor a receber e a divisão aberta pelo grupo dizia que estava tudo quitado. Eram dois cadastros da mesma pessoa, e o grupo usava o que não estava conectado. A tela de Divisão também abria o detalhe lá no fim, longe de onde eu tocava.

**O que pedi.** Uma ordem que fizesse sentido na tela e que o cadastro repetido fosse resolvido.

**O que mudou.** O detalhe da pessoa abre logo abaixo do saldo dela. Quando há dois cadastros com o mesmo nome, o app avisa e junta se a pessoa confirmar. O que foi lançado no cadastro solto depois do aceite passa para a outra conta. Foi testado no navegador com dados inventados, ainda não num iPhone.

## Now, next, later

Priorizo comparando o impacto nas minhas metas com o esforço de desenvolvimento. Uma meta atual é não investir muito dinheiro no projeto.

| Quando | Item | Por que importa | Esforço |
|---|---|---|---|
| **Now** | Observability e métricas de produto | Saber se o app está no ar, se quem usa consegue importar e quantas categorias sugeridas são aceitas sem troca | Maior |
| **Next** | Notificação no celular quando lançarem uma despesa com você | Hoje a pessoa só descobre se abrir o app | Médio |
| **Next** | A cada extrato importado, conferir se o que estava agendado saiu | Um lançamento futuro que não se confirmou continua no app como gasto | Médio |
| **Next** | Limite mensal e por categoria | Dá ao ritmo de gasto uma linha de chegada | Médio |
| **Next** | Tela "Sobre a IA" antes da análise | Mostrar o que é enviado antes de enviar | Pequeno |
| **Next** | Baixar os lançamentos | Hoje o app só importa | Pequeno |
| **Later** | Ler a CVM em segundo plano e os balanços trimestrais | A tela espera a leitura, e só entram os anuais | Maior |
| **Later** | Retrospectiva do ano, para 2027 | Um fechamento que dá vontade de mostrar | Médio |
| **Later** | Conquistas, chat com IA e metas | Só entram se eu for usar | Médio a maior |

Sincronizar com os bancos ficou fora por decisão: não pedir conexão com o banco é parte da proposta.

Uma limitação continua: o app conta no máximo 11 anos pagando dividendos, e a nota máxima desse item pede 20.
