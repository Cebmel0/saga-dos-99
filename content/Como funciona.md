---
title: Como funciona
---

**A Saga dos 99 é uma campanha de Ragnarok Online entre amigos.** Rodamos um servidor próprio, em pré-renewal (o Ragnarok clássico, com teto no nível 99), que só fica aberto nos dias de encontro. A meta de longo prazo é zerar o jogo com todas as classes.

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
| Cada run começa do zero | Todo mundo cria um personagem novo, que já nasce em Izlude como Aprendiz nível 10/10 e vai a pé até Prontera; a Mestra das Classes, na praça de Prontera, faz a primeira classe e depois a segunda (nível de classe 40), sem quest. As expandidas (Super Aprendiz, Ninja, Justiceiro e Taekwon, com as evoluções Mestre Taekwon e Espiritualista) estão liberadas desde a primeira run |
| Equipamento inicial | Na loja de armaduras de Prontera, o Intendente da Guilda vende por 1z um kit básico com a arma da sua classe e 500 Poções Vermelhas Compactas; o kit fica preso ao personagem e não pode ser vendido, trocado nem guardado para a próxima run |
| Slots em equipamentos | Na praça de Prontera, o Ourives da Guilda abre slots em armas e armaduras que têm versão com mais slots, por zeny, com 50% de êxito; se falhar, perde-se só o zeny e a peça fica como estava, com refino e cartas encaixadas |
| Troca de caixas | Na praça de Prontera, o Colecionador de Caixas troca Old Blue Box (1 ponto) e Old Purple Box (5 pontos), de quest ou de drop, por equipamentos úteis para as builds, minérios e consumíveis. Os preços vão de 1 a 150 pontos. O equipamento comprado volta em todas as runs seguintes, preso ao personagem e sem refino nem cartas |
| Itens de quest | Na praça de Prontera, o Mercador de Itens de Quest vende por zeny os materiais com drop muito baixo que travam quests originais, como a das espadas amaldiçoadas de Comodo. Cada personagem compra só a quantidade que a quest pede. Os preços vão de 2.000 a 150.000z por unidade, e o conjunto completo das espadas custa 1.310.000z |
| Objetivo claro por run | Chegar ao 99 e derrotar o boss escolhido para aquela run |
| Falhar tem consequência | Se a party inteira morrer no boss, a run não conta |
| Progressão entre runs | Ao fim da run, cada jogador guarda **um equipamento** para o personagem da próxima; consumíveis, materiais e cartas vão para um cofre coletivo |
| Recompensa por vencer a run | Cada boss derrotado dá um item especial para a guilda, um só, que vale em todas as runs seguintes; no começo de cada run, o grupo escolhe quem fica com ele. O primeiro é a Presilha da Ganância, que puxa os itens do chão. Lista em [[O Relicário]] |
| Moeda que atravessa as runs | Ao fim da run, o zeny vai para um cofre coletivo (perde 30% por run); na seguinte, ele é dividido em partes iguais entre os jogadores daquela run, e cada um saca até a sua |
| Mapa que vai sendo revelado | Não há teleporte livre: a Kafra só leva a cidades, campos e entradas de masmorra que alguém do grupo já visitou, em qualquer run |
| Atalhos desbloqueados | Quest de acesso a masmorra (Kiel Hyre, Thanatos, Laboratório de Lighthalzen, Santuário de Rachel, Amatsu, Ilha da Tartaruga, Ilha sem Nome e Abadia Profanada) feita por alguém do grupo libera a entrada para todos, nesta run e nas seguintes |
| Quests que não se repetem | Quest original do Ragnarok concluída numa run já vem concluída nos personagens da mesma conta nas runs seguintes, sem pagar o prêmio de novo. O que ela abre fica aberto para você desde o começo. Lista em [[Quests que passam de run]] |
| Base que vai sendo construída | Campo ou andar de masmorra limpo e com o Chefe do Território derrotado vira território da guilda; ao lado dos portais, o grupo paga para montar um assentamento com vendedor de poções, Kafra, curandeiro e vendedor de utilidades, que continua nas runs seguintes. Cada assentamento completo (Vila) dá um bônus permanente a todas as contas |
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
- Sete quests próprias do servidor terminam numa escolha da guilda, uma por run, com consequências a partir da run seguinte. Quais são, só jogando para descobrir. A lista está em [[Missões novas e exclusivas]].
- Boss nunca enfrentado fica mais forte a cada run.
- Cada run sorteia um modificador (mais EXP, mais drop, mais monstros etc.). A primeira run não tem modificador: é o test drive.
- O teleporte só leva a lugares que o grupo já visitou, e os caminhos abertos valem para as runs seguintes.
- Mapa conquistado vira território da guilda e pode ganhar um assentamento, que aparece ao lado de todos os portais do mapa que levam a outro mapa. O jogo mostra no chat quantos abates faltam: ao entrar no mapa e a cada 10% da limpeza. Quem mata vê a contagem num balão sobre o personagem a cada abate. Para ver a qualquer momento, use `@territorio`.

Detalhes em [[As Leis do Mundo]]. O retrato atualizado fica em [[O Estado do Mundo]].

## Regras resumidas

1. Personagem novo a cada run.
2. Cada jogador escolhe uma classe que ele ainda não zerou. Se um jogador zerou de Cavaleiro, outro ainda pode ser Cavaleiro numa run seguinte. Na mesma run, cada classe só tem um jogador.
3. A run termina quando a party chega ao 99 e derrota o boss.
4. Cada jogador leva um equipamento para a run seguinte, com refino e cartas encaixadas (inclusive de MVP). Consumíveis, materiais e cartas soltas (menos as de MVP) vão para o cofre da guilda.
5. O servidor roda com rates aceleradas (ponto de partida: 20x de EXP e cartas em 100x, ou seja, uma carta comum cai em 1% dos abates), para que a run caiba em um encontro. O valor será ajustado depois da primeira run.
6. As classes têm um rebalanceamento próprio: várias habilidades conjuram mais rápido, duram mais ou causam mais dano que no Ragnarok original, para deixar todas as classes viáveis em grupo. A primeira leva vale desde a Era I; novas levas entram entre as Eras. Bênção e Aumentar Agilidade valem para o grupo inteiro por perto, com o custo de SP de sempre, e nenhuma habilidade gasta gemas. Pneuma não exige mais Teleporte nem Portal.
7. Refino não quebra equipamento. Até +5 a chance de acerto é 100%; de +6 em diante, 50%. Se a tentativa falhar, perde-se só o minério e o zeny; o item fica com o mesmo refino e as mesmas cartas.
8. Para conquistar um campo ou andar de masmorra, abata tantos monstros quanto o mapa tem e derrote o Chefe do Território que aparece, maior que os outros e com uma aura (HP x5, dano x2, drops melhores). Ao lado de cada portal de saída fica um Marco do Assentamento, que vende os estágios: Acampamento por 30.000 z (poções, asas e flechas), Posto por mais 80.000 z (Kafra) e Vila por mais 200.000 z (curandeiro e utilidades). O assentamento continua nas runs seguintes. A Vila também dá um bônus permanente para todas as contas, diferente em cada mapa e sem limite de soma: o Marco mostra qual é antes do pagamento, `@bonus` lista os que já valem e a lista completa está em [[Bônus das Vilas]]. Enquanto o Chefe de um mapa não aparece, a Asa de Mosca (que não é gasta) e o Teleporte não funcionam nele; depois que ele surge, e no território já conquistado, voltam a funcionar. Asa de Borboleta, Portal, Salto, Recuo e Corrida valem sempre. Cada andar de masmorra é um território separado; a Kafra só teleporta até a entrada da masmorra, mas quem salva na Kafra de um andar volta para ele ao morrer. Para aprender na prática, comece pela quest do Tobias, na praça de Prontera (ver [[Missões novas e exclusivas]]).
9. Comodidades para a run caber no encontro: reset de atributos e habilidades grátis até o nível 40 e pago depois disso (de 50.000 z por serviço entre os níveis 41 e 50 até 300.000 z entre 91 e 99, com 50.000 z a mais por dezena; atributos e habilidades são cobrados separados), remoção de cartas sem falha (por zeny), armazém da guilda que dura só a run, gemas (usadas em algumas poções do Alquimista da Guilda) e flechas à venda perto da Mestra das Classes, Kafra e loja de utilidades no centro da praça de Prontera, roupas de 3ª e 4ª classe, cores e penteados de graça e só como visual (Alfaiate da Guilda, na praça), habilidades de quest das classes (platina) liberadas sem quest, peso base dobrado e metade da perda de EXP ao morrer. O homúnculo do Alquimista não sente fome e está sempre com a intimidade alta, então não precisa de comida e pode evoluir assim que o dono tiver a Pedra Filosofal. As habilidades S.B.R.44 e Explosão Biológica gastam essa intimidade, que leva 1 hora para encher de novo, e o S.B.R.44 não funciona contra MVP.
10. Ninguém precisa de um personagem só para forjar ou fazer poções: na praça de Prontera, o Ferreiro da Guilda forja armas (com elemento e Fragmentos de Estrela, se quiser) e o Alquimista da Guilda prepara poções, com 100% de êxito. Eles não vendem nada pronto: cobram os mesmos materiais do ofício (metais, pedras, martelo ou Mini Fornalha, ervas, frascos e Tigela de Mistura). O Chefe de Cozinha, ao lado do Alquimista, segue a mesma lógica: faz sucos (1 fruta e 1 garrafa vazia) e as comidas de atributo (+1 a +10 por 20 minutos) com os ingredientes da receita, sem livro nem kit de culinária.
11. O servidor tem quests próprias, que não existem no Ragnarok original. Onde cada uma começa e o nível estão em [[Missões novas e exclusivas]]. Nos lugares com quest de combate, o MVP só aparece depois que alguém do grupo a termina, e isso recomeça a cada run. A exceção é o Golden Thief Bug, que está sempre lá.
12. Todas as classes têm Recuo Rápido, Salto e Corrida, sem gastar pontos. A distância depende da classe:

| Classes | Recuo Rápido | Salto | Corrida |
| --- | --- | --- | --- |
| Gatuno, Mercenário, Arruaceiro | 5 células, sem recarga | 6 células, recarga de 2 s | 1 s para largar |
| Arqueiro, Caçador, Bardo, Odalisca, Monge, Ninja, Justiceiro | 3 células | 4 células | 1 s para largar |
| Espadachim, Mercador e as segundas classes deles | 2 células | 4 células | 1,5 s para largar |
| Aprendiz, Super Aprendiz, Mago, Noviço e as demais classes deles | 2 células | 2 células | 1,5 s para largar |
| Taekwon, Mestre Taekwon, Espiritualista | 3 células | com pontos, até 10 células | com pontos, até largar na hora |

Onde a tabela não diz outra coisa, o Recuo Rápido e o Salto têm 3 s de recarga. Na diagonal, o Salto alcança um pouco menos. Ele passa por cima de paredes e água, mas não funciona dentro das casas nem em mapas que proíbem teleporte. A Corrida segue em linha reta até ser usada de novo ou até bater em algo. DES encurta o preparo dos dois.

As regras completas, com o tom da campanha, estão em [[O Códex]]. O andamento das classes fica em [[O Panteão]].

## O que você precisa para jogar

- Um PC com Chrome ou Edge. O jogo roda no navegador, não precisa baixar nada.
- O Tailscale instalado e o convite do grupo aceito.
- Disponibilidade para o dia do encontro.

O passo a passo para entrar está em [[Como entrar no servidor]].
