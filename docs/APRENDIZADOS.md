# Aprendizados

## 1. Tenha um número para conferir

O leitor de faturas parecia funcionar. Para saber se funcionava mesmo, dá para comparar a soma do que ele lê com o total que a própria fatura declara. Depois de recuperar os lançamentos perdidos entre as colunas, ainda sobravam diferenças, de centavos a milhares de reais. Todas tinham a mesma causa: o estorno com o sinal de menos separado do número, importado como despesa.

Vale para qualquer importação: procure no arquivo um total que sirva de prova.

## 2. Um padrão de texto engana fácil

`16/06` pode ser a parcela 16 de 6 (impossível) ou o dia 16 de junho. Nas descrições reais, 267 casavam com o formato de parcela e só 57 eram parcelas. O resto era PIX com a data no texto.

A regra final exige várias coisas ao mesmo tempo: pelo menos duas ocorrências, mesma data de compra, mesmo valor e números de parcela sem repetição.

## 3. Mostrar a empresa errada é pior que não mostrar nada

Para ir do código da ação aos balanços na CVM, o app compara nomes de empresas. Dois erros desse tipo apareceram: a Taesa apontando para outra companhia, e o código da Energisa apontando para a Engie.

Hoje existe uma lista curta de correspondências conferidas à mão, com prioridade sobre a comparação automática, e um teste que impede a Energisa de voltar a apontar para a Engie.

## 4. Dado oficial também tem sotaque

O app procurava no fluxo de caixa uma linha com "pagamento" e "dividendo". Algumas empresas escrevem "Pagamento de Proventos". Sem essa linha, 7 dos 10 indicadores sumiam e a confiança do score caía para 30%.

Ampliar a busca trouxe de 24 a 31 empresas por ano para dentro, e nenhuma perdeu dado na conferência dos balanços de 2023 a 2025.

## 5. "Não se aplica" é diferente de zero

Banco não tem dívida/EBITDA que faça sentido. Se o score tratasse o campo vazio como zero, o setor inteiro sairia punido. O indicador ausente sai da conta e o peso se redistribui entre os que existem.

Isso cria outro risco: uma nota alta calculada com poucos dados. Por isso há um segundo número, a confiança, que mostra quanto da análise está preenchida.

## 6. A primeira explicação pode estar errada

O saldo não batia e havia um culpado convincente: um pagamento contado no lugar errado. O plano de correção chegou a ser escrito. A investigação no banco mostrou que remover o "erro" faria dívidas já pagas voltarem, porque o problema era o mesmo gasto gravado duas vezes.

O plano foi revisado, com a descoberta registrada no topo do documento. A migração só podia rodar depois de uma conferência em que cada centavo estivesse explicado.

## 7. Antes de convidar alguém, liste o que pode vazar

A spec multiusuário começou por um diagnóstico do que já existia. Apareceram tabelas sem dono, um mês de referência que só podia existir uma vez no banco inteiro e uma análise por IA que dois usuários acabariam compartilhando.

## 8. Dá para compartilhar sem abrir o banco do outro

Para duas pessoas verem o mesmo gasto, a saída óbvia era um registro compartilhado. A escolhida foi outra: cada conta guarda a própria linha, e uma cópia é criada do outro lado depois que a conexão é aceita. Nenhuma consulta lê dados de outra pessoa, e apagar uma conta continua simples.

## 9. O servidor tem limites que o notebook não mostra

- Em uma instância de 512 MB, dois processos carregando pandas e o leitor de PDF não cabem. Ficou um, com threads.
- O tempo limite padrão de 30 segundos mataria a leitura dos arquivos da CVM. Subiu para 120.
- A triagem de ativos passaria até disso, então roda em segundo plano.
- Com SQLite em disco temporário, cada publicação apagaria os dados.
- O app se recusa a subir em produção com a chave secreta de exemplo.

## 10. Ferramenta aplica regra, recomendação é outra coisa

O câmbio mostra onde a cotação está na faixa dos últimos 90 dias. O planejador de aporte usa o score mínimo, o preço-teto e o peso-alvo que a pessoa definiu. As telas dizem que não é recomendação de investimento.

## 11. Regra escrita vira teste

São 89 regras numeradas, cada uma marcada como confirmada no código ou apenas deduzida, e os números aparecem nas mensagens de commit. A suíte roda em um banco descartável.

## 12. Construir com IA: testar antes de avançar

Dos 123 commits, 117 têm o Claude como coautor. Eu não fazia revisão de código. Mas toda funcionalidade era testada antes de eu partir para melhorias ou para uma nova.

## 13. Meça o contraste com um script

No modo escuro, vi a olho o saldo quase invisível e um botão claro demais. Depois escrevi um script que mede o contraste de todo texto visível em cada tela. Ele achou duas etiquetas um pouco abaixo de 4,5:1 que eu não tinha notado e confirmou que o resto passava. Um teste de controle, com um texto ilegível de propósito, mostrou que a medição realmente pegava o erro.

## 14. Recuperar senha é um ponto de entrada

Um link de redefinição funciona como uma senha temporária enviada por e-mail. Por isso o desenho teve cuidados que o resto do login não pedia: resposta igual para conta que existe e que não existe, token guardado só como hash, link montado com um endereço fixo e não com o da requisição, e sessões antigas derrubadas na troca. Cada um virou um teste.

## 15. Um teste que sempre passa pode não conferir nada

Para saber se os testes do nome novo valiam alguma coisa, desfiz o nome em oito pontos do código, um de cada vez, e rodei tudo. Sete quebras foram pegas. Uma não: o teste chamava o e-mail de convite só com o nome de quem convida, então o texto usado sem esse nome nunca era lido. Quebrar o código de propósito e ver se algum teste reclama custou poucos minutos e achou um buraco que 1.339 testes passando não mostravam.

## 16. Confira o nome onde as pessoas procuram

A busca na web disse que o nome que eu preferia estava livre. Na App Store, havia dois apps com ele. A ferramenta não enxergava a loja, e eu aceitei a resposta sem checar a fonte. Agora, para nome, a consulta é na App Store, na Google Play e no INPI, feitas por mim.

## 17. Prepare o teste do jeito que o primeiro usuário chega

Meus testes começam renomeando a pessoa titular para um nome fixo, para as contas ficarem legíveis. Esse atalho escondia um defeito: numa instalação nova, a titular se chamava "Usuário Padrão" e aparecia assim nos saldos de grupo. Só apareceu quando abri o app com banco vazio e percorri o caminho de quem acabou de instalar. O teste que cobre o caso agora roda um app novo, em outro processo e outro banco, sem nenhum preparo.

## 18. A política de privacidade acompanha a infraestrutura

O texto foi escrito quando o app rodava no meu computador. Ao mudar para um servidor, duas frases deixaram de ser verdade: a exclusão sem cópia e o silêncio sobre onde os dados ficam. Hoje um teste confere se o prazo das cópias escrito na política é o mesmo do script do servidor.

## 19. Quem testa não conta tudo

Esperar que a pessoa lembre de relatar um problema perde a maior parte deles. Anotar o que aconteceu e perguntar na hora, com um toque, pede quase nada de quem usa.

## 20. Um defeito pode ficar quieto até alguém ler

A troca de senha deixava a sessão com uma referência circular. Funcionava porque nada lia aquele valor depois. A primeira funcionalidade que leu fez o teste estourar.

## 21. Conferir o que a outra pessoa vê

A despesa chegava na segunda conta e o saldo batia, mas a lista de lá aparecia vazia. Num app de duas pontas, o teste precisa entrar como a segunda pessoa e olhar a tela dela.

## 22. Um defeito visto costuma ter vizinhos

Os prints mostravam dois botões sem estilo. A medição de todos achou seis, além do "Escolher arquivo" no padrão do navegador e da fonte trocada.

## 23. Medir a melhora antes de anunciar

Comparar a descrição inteira parecia que ia resolver a classificação. Medido no histórico, o acerto total subiu menos de um ponto. A maior parte do que o app ainda não acerta é lugar que nunca tinha aparecido, e aí comparar texto não ajuda.
