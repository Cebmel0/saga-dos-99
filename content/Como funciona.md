---
title: Como funciona
---

**A Saga dos 99 é uma campanha de Ragnarok Online entre cinco amigos.** Rodamos um servidor próprio, em pré-renewal (o Ragnarok clássico, com teto no nível 99), que só fica aberto nos dias de encontro. A meta de longo prazo é zerar o jogo com todas as classes.

## Por que fazer isso

- **Juntar a galera.** O jogo é a desculpa para marcar encontros regulares, presenciais ou a distância.
- **Jogar com classes que nunca jogamos.** Ninguém zera a mesma classe duas vezes, então cada um acaba experimentando o jogo de um jeito novo.
- **Ter um objetivo que dura anos.** Com mais de 30 classes para zerar, o projeto tem fôlego para muitos encontros.

## Os encontros

- Cada encontro é uma **LAN party**. Pode ser na casa de alguém ou online, cada um no seu PC, conectado por uma rede privada (Tailscale).
- O servidor só abre durante os encontros. Fora deles, ninguém joga, então ninguém fica para trás.
- A ideia é um encontro por semestre, com espaço para ajustar conforme a agenda do grupo.

## A mecânica: runs no estilo roguelike

Cada encontro é uma **run**, e o projeto pega emprestada a estrutura dos jogos roguelike:

| Ideia roguelike | Como funciona aqui |
| --- | --- |
| Cada run começa do zero | Todo mundo cria um personagem novo, que já nasce em Prontera como Aprendiz nível 10/10; a Mestra das Classes, na praça, faz a primeira classe e depois a segunda (nível de classe 40), sem quest. As expandidas (Super Aprendiz, Ninja, Justiceiro e Taekwon, com as evoluções Mestre Taekwon e Espiritualista) estão liberadas desde a primeira run |
| Equipamento inicial | Na loja de armaduras de Prontera, o Intendente da Guilda vende por 1z um kit básico com a arma da sua classe e 500 Poções Vermelhas Compactas; o kit fica preso ao personagem e não pode ser vendido, trocado nem guardado para a próxima run |
| Slots em equipamentos | Na praça de Prontera, o Ourives da Guilda abre slots em armas e armaduras que têm versão com mais slots, por zeny, com 50% de êxito; se falhar, perde-se só o zeny e a peça fica como estava, com refino e cartas encaixadas |
| Objetivo claro por run | Chegar ao 99 e derrotar o boss escolhido para aquela run |
| Falhar tem consequência | Se a party inteira morrer no boss, a run não conta |
| Progressão entre runs | Ao fim da run, cada jogador guarda **um equipamento** para o personagem da próxima; consumíveis, materiais e cartas vão para um cofre coletivo |
| Recompensa por vencer a run | Cada boss derrotado dá um item especial para a guilda, um só, que vale em todas as runs seguintes; no começo de cada run, o grupo escolhe quem fica com ele. O primeiro é a Presilha da Ganância, que puxa os itens do chão. Lista em [[O Relicário]] |
| Moeda que atravessa as runs | Ao fim da run, o zeny vai para um cofre coletivo (perde 30% por run); na seguinte, cada um saca até 1/5 |
| Mapa que vai sendo revelado | Não há teleporte livre: a Kafra só leva a cidades, campos e entradas de masmorra que alguém do grupo já visitou, em qualquer run |
| Atalhos desbloqueados | Quest de acesso a masmorra (Kiel Hyre, Thanatos, Laboratório de Lighthalzen, Santuário de Rachel, Amatsu, Ilha da Tartaruga, Ilha sem Nome e Abadia Profanada) feita por alguém do grupo libera a entrada para todos, nesta run e nas seguintes |
| Base que vai sendo construída | Campo ou andar de masmorra limpo e com o Chefe do Território derrotado vira território da guilda; na entrada, o grupo paga para montar um assentamento com vendedor de poções, Kafra, curandeiro e vendedor de utilidades, que continua nas runs seguintes. Cada assentamento completo (Vila) dá um bônus permanente a todas as contas |
| Objetivo de longo prazo | As quests dos Selos Divinos somam o progresso de todas as runs; quando os quatro selos caem, o líder da guilda forja um item divino |
| Loja entre runs | Um mercador vende cartas das espécies mais caçadas na run anterior |
| Conteúdo que vai sendo desbloqueado | A classe que você zerou sai da sua lista (os outros ainda podem jogá-la); as transclasses só liberam depois que o grupo zerar as 13 classes do Primeiro Círculo (as expandidas não entram nessa conta) |

O resultado é um ciclo curto e intenso (uma run por encontro), com uma progressão lenta que acompanha o grupo ao longo dos anos.

## O mundo reage às escolhas

O servidor guarda o que acontece em cada run e muda o mundo para a run seguinte:

- Mapa muito caçado abre com menos monstros na run seguinte e se recupera aos poucos. A conta é por espécie: abater numa run 75% do que o mapa abriga dela corta a população pela metade, e a queda máxima é de 80%.
- Mapa abandonado fica mais cheio e, com o tempo, ganha um mini-boss.
- O monstro que matar um jogador volta nas runs seguintes como um mini-boss com nome, até alguém derrotá-lo.
- Cada morte deixa uma lápide no local.
- A quest da caverna de Payon (nível 50 ou mais, começa com o Coveiro Dalseok, na entrada da caverna) termina numa escolha da guilda, uma por run. Quebrar o sino corta os mortos-vivos da caverna pela metade; devolvê-lo aumenta em 50% e dá a cada um deles 1% de chance extra de soltar uma Old Blue Box. Vale a partir da run seguinte, até outra escolha.
- A quest da torre de Geffen (nível 60 ou mais, começa com Osric, no bar de Geffen) também termina numa escolha da guilda, uma por run. Fechar a porta corta os monstros comuns da masmorra de Geffen pela metade; abrir aumenta em 50%. Vale a partir da run seguinte, até outra escolha.
- As duas quests de Morroc terminam do mesmo jeito, cada uma com a sua escolha por run. A da Pirâmide (nível 50 ou mais) começa com Dalila, no acampamento: pagar o aluguel do rei corta os monstros comuns da Pirâmide pela metade; rasgar o contrato aumenta em 50%. A da Esfinge (nível 60 ou mais) começa com Yasmin, no mesmo acampamento: contar a verdade corta os da Esfinge pela metade; guardar o silêncio aumenta em 50%. Nas duas, a escolha que aumenta dá a cada monstro comum 1% de chance extra de soltar uma Old Blue Box.
- As duas quests de Alberta seguem o mesmo molde e começam no porto. A do Navio Naufragado (nível 45 ou mais) começa com Martim: dispensar a tripulação corta os monstros comuns do Navio pela metade; dar ordem de zarpar aumenta em 50%. A da Ilha da Tartaruga (nível 70 ou mais) começa com Jornadan, que paga a primeira viagem: devolver a lasca corta os da Ilha pela metade; levar a lasca aumenta em 50%. Nas duas, a escolha que aumenta dá a cada monstro comum 1% de chance extra de soltar uma Old Blue Box.
- A quest de Izlude e Byalan (nível 50 ou mais, começa com Jacira, perto da marina de Izlude) também termina numa escolha da guilda, uma por run. Deixar Baltasar descer ao mar corta os monstros comuns de Byalan pela metade; mandá-lo para casa aumenta em 50% e dá a cada um 1% de chance extra de soltar uma Old Blue Box. Vale a partir da run seguinte, até outra escolha.
- Boss nunca enfrentado fica mais forte a cada run.
- Cada run sorteia um modificador (mais EXP, mais drop, mais monstros etc.). A primeira run não tem modificador: é o test drive.
- O teleporte só leva a lugares que o grupo já visitou, e os caminhos abertos valem para as runs seguintes.
- Mapa conquistado vira território da guilda e pode ganhar um assentamento na entrada. O jogo mostra no chat quantos abates faltam: ao entrar no mapa e a cada 10% da limpeza. Quem mata vê a contagem num balão sobre o personagem a cada abate. Para ver a qualquer momento, use `@territorio`.

Detalhes em [[As Leis do Mundo]]. O retrato atualizado fica em [[O Estado do Mundo]].

## Regras resumidas

1. Personagem novo a cada run.
2. Cada jogador escolhe uma classe que ele ainda não zerou. Se o Carlos zerou de Cavaleiro, o Rafa ainda pode ser Cavaleiro numa run seguinte. Na mesma run, cada classe só tem um jogador.
3. A run termina quando a party chega ao 99 e derrota o boss.
4. Cada jogador leva um equipamento para a run seguinte, com refino e cartas encaixadas (inclusive de MVP). Consumíveis, materiais e cartas soltas (menos as de MVP) vão para o cofre da guilda.
5. O servidor roda com rates aceleradas (ponto de partida: 50x de EXP e cartas em 100x, ou seja, uma carta comum cai em 1% dos abates), para que a run caiba em um encontro. O valor será ajustado depois da primeira run.
6. As classes têm um rebalanceamento próprio: várias habilidades conjuram mais rápido, duram mais ou causam mais dano que no Ragnarok original, para deixar todas as classes viáveis num grupo de cinco. A primeira leva vale desde a Era I; novas levas entram entre as Eras. Bênção e Aumentar Agilidade valem para o grupo inteiro por perto, com o custo de SP de sempre, e nenhuma habilidade gasta gemas. Pneuma não exige mais Teleporte nem Portal.
7. Refino não quebra equipamento. Até +5 a chance de acerto é 100%; de +6 em diante, 50%. Se a tentativa falhar, perde-se só o minério e o zeny; o item fica com o mesmo refino e as mesmas cartas.
8. Para conquistar um campo ou andar de masmorra, abata tantos monstros quanto o mapa tem e derrote o Chefe do Território que aparece (HP x5, dano x2, drops melhores). Na entrada, o Marco do Assentamento vende os estágios: Acampamento por 30.000 z (poções, asas e flechas), Posto por mais 80.000 z (Kafra) e Vila por mais 200.000 z (curandeiro e utilidades). O assentamento continua nas runs seguintes. A Vila também dá um bônus permanente para todas as contas, diferente em cada mapa e sem limite de soma: o Marco mostra qual é antes do pagamento, `@bonus` lista os que já valem e a lista completa está em [[Bônus das Vilas]]. Cada andar de masmorra é um território separado; a Kafra só teleporta até a entrada da masmorra, mas quem salva na Kafra de um andar volta para ele ao morrer. Para aprender na prática, fale com o Tobias, na praça de Prontera: a quest dele leva ao campo dos Rockers e passa por tudo isso, da caça ao primeiro Acampamento, com recompensas no caminho.
9. Comodidades para a run caber no encontro: reset de atributos e habilidades grátis até o nível 40 e pago depois disso (de 50.000 z por serviço entre os níveis 41 e 50 até 300.000 z entre 91 e 99, com 50.000 z a mais por dezena; atributos e habilidades são cobrados separados), remoção de cartas sem falha (por zeny), armazém da guilda que dura só a run, gemas (usadas em algumas poções do Alquimista da Guilda) e flechas à venda perto da Mestra das Classes, Kafra e loja de utilidades no centro da praça de Prontera, habilidades de quest das classes (platina) liberadas sem quest, peso base dobrado e metade da perda de EXP ao morrer. O homúnculo do Alquimista não sente fome e está sempre com a intimidade alta, então não precisa de comida e pode evoluir assim que o dono tiver a Pedra Filosofal. As habilidades S.B.R.44 e Explosão Biológica gastam essa intimidade, que leva 1 hora para encher de novo, e o S.B.R.44 não funciona contra MVP.
10. Ninguém precisa de um personagem só para forjar ou fazer poções: na praça de Prontera, o Ferreiro da Guilda forja armas (com elemento e Fragmentos de Estrela, se quiser) e o Alquimista da Guilda prepara poções, com 100% de êxito. Eles não vendem nada pronto: cobram os mesmos materiais do ofício (metais, pedras, martelo ou Mini Fornalha, ervas, frascos e Tigela de Mistura). O Chefe de Cozinha, ao lado do Alquimista, segue a mesma lógica: faz sucos (1 fruta e 1 garrafa vazia) e as comidas de atributo (+1 a +10 por 20 minutos) com os ingredientes da receita, sem livro nem kit de culinária.
11. Prontera está sem água e há uma quest sobre isso. Ela começa com a Benta, na fila da fonte da praça, passa pelos quatro andares dos esgotos e termina no Golden Thief Bug. Pode ser feita em party e só acontece uma vez: quando o Golden Thief Bug cai, a cidade fica curada para sempre e a fonte passa a recuperar HP e SP de graça, uma vez a cada 5 minutos. Vale começar antes de alguém derrubar o monstro.
12. Seis quests de habilidade (Alquimista, Bardo, Arruaceiro, Mercenário, Templário e Sábio) podem ser feitas por qualquer classe, para conhecer a história de cada ofício. O Cronista das Guildas, na praça de Prontera, diz onde cada uma começa e o nível sugerido. Elas não ensinam a habilidade: dão 100.000 z, EXP e um pacote de itens do ofício, uma vez por conta em cada run. Quem fechar as seis, na mesma run ou em várias, ganha o título "Amigo das Guildas" e um chapéu só visual.
13. Al de Baran tem uma quest sem combate e sem nível mínimo, que explica a Corporação Kafra enquanto o jogador atravessa a cidade. Ela começa com a Sylvia, na rua sul, e termina dentro da sede. Paga 25% e depois 50% da EXP do nível e uma Kafra Band, uma vez por conta em cada run. Cada jogador faz a sua, mesmo em party, e ela não muda nada na run seguinte.

As regras completas, com o tom da campanha, estão em [[O Códex]]. O andamento das classes fica em [[O Panteão]].

## O que você precisa para jogar

- Um PC com Chrome ou Edge. O jogo roda no navegador, não precisa baixar nada.
- O Tailscale instalado e o convite do grupo aceito.
- Disponibilidade para o dia do encontro.

O passo a passo para entrar está em [[Como entrar no servidor]].
