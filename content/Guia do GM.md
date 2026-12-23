---
title: Guia do GM
---

Roteiro de quem organiza a campanha, em ordem: o que fazer antes de abrir o servidor, durante a Era e depois que o Senhor cai. Os jogadores não precisam ler.

## Antes da Era

### Nos dias anteriores

- [ ] Escolher com a guilda o Senhor da Era, no [[O Bestiário dos Senhores|Bestiário]], e combinar data e local.
- [ ] Confirmar quantos vão jogar. O número é usado na cota do cofre.
- [ ] Mandar o convite do Tailscale e o [[Como entrar no servidor|passo a passo]] para quem ainda não tem.
- [ ] Da Era II em diante, conferir se a Era anterior foi fechada (ver [Depois da Era](#depois-da-era)).
- [ ] Fazer o backup do banco.
- [ ] Atualizar o servidor: `git pull` e `aplicar.bat`.
- [ ] Pedir a alguém de fora da casa para testar o login.

### No dia, com o servidor ligado

1. Desligar a suspensão automática do PC do servidor.
2. Ligar o banco de dados, o servidor e o cliente do navegador, nessa ordem.
3. Entrar com a conta de GM e definir o Senhor: `@sagaboss <número do monstro>`. O Eddga, por exemplo, é `@sagaboss 1115`. Se ele vive num lugar com missão da Saga, só aparece depois dela: `@sagamvp` mostra quem está preso ou solto. Enquanto a estrada do norte estiver fechada, não escolha um Senhor que viva de Juno para cima.
4. Da Era II em diante, informar quantos jogam: `@sagajogadores <número>`. Sem isso, ninguém saca a cota do cofre. Se alguém entrar depois, repita o comando com o número novo, de preferência antes dos saques.
5. Conferir tudo com `@sagastatus`: Era, Senhor, cofre, jogadores e cota.
6. Sortear a ordem de escolha das classes.
7. Refundar a guilda. O líder dela é o único que pode forjar item divino.
8. Da Era II em diante, lembrar os jogadores de resgatar a relíquia, sacar a cota, dividir os troféus e ver o Mercador de Cartas.

## Durante a Era

- Os comandos de GM servem só para preparar a Era. É a lei 44 do [[O Códex|Códex]].
- Não repita o `@sagaboss` depois que o Senhor cair: o comando apaga a vitória e fecha os depósitos.
- Se a party inteira morrer no Senhor, a Era não conta.

## Depois da Era

### Com o servidor ainda ligado

O Senhor caiu e o jogo avisou que o Tesoureiro aceita depósitos. Antes de desligar:

- [ ] Conferir com `@sagastatus` se o Senhor aparece como derrotado.
- [ ] Conferir com `@sagazerada` se as classes de quem chegou ao 99 foram marcadas. Quem não estava online na party precisa ser marcado à mão: `@sagazerada <personagem> <número da classe>`.
- [ ] Cada jogador entrega **uma relíquia** ao Guardião das Relíquias.
- [ ] Todos depositam zeny, consumíveis, materiais e cartas no Tesoureiro. **O que ficar nos personagens, na Kafra ou nas Arcas da Guilda se perde.**
- [ ] Anotar o que vai para a crônica: a party, as classes, as relíquias e as histórias.

### Com o servidor desligado

1. Fazer o backup do banco.
2. Dar `git pull` na pasta do repositório do servidor. Sem a versão atual, as escolhas da guilda nas [[Missões novas e exclusivas|missões]] podem não valer na Era seguinte.
3. Simular o fechamento e conferir o relatório: `python tools\saga_mundo.py fechar --simular`.
4. Fechar de verdade: `python tools\saga_mundo.py fechar`. Isso esvazia a Kafra e as Arcas, muda o mundo e prepara a Era seguinte.
5. Enviar ao repositório os arquivos gerados (commit e push).
6. Rodar o `aplicar.bat`, para a próxima Era já abrir com o mundo novo.

### No site

- [ ] Escrever a crônica na página da Era.
- [ ] Atualizar [[O Estado do Mundo]] com o relatório do fechamento.
- [ ] Atualizar [[O Panteão]], [[O Relicário]] e o resultado no [[O Bestiário dos Senhores|Bestiário]].
- [ ] Criar a página da próxima Era.
