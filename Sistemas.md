# Sistema de Mudanças de Tela

Existem três telas principais durante o jogo: Mapa, Propriedades e Eventos. A movimentação entre as telas é através de um swipe horizontal rápido. a tela principal é o Mapa, com um swipe para a direita temos acesso a tela de Eventos, para a esquerda a tela de Propriedades. O movimento inverso volta para o mapa.

# Sistema de Movimento de Câmera

Na tela de Mapa o usuário pode mover sua câmera horizontalmente e verticalmente para ver outros lugares. O comando é feito usando o movimento do dedo na Touch Screen.

# Sistema de Controle de Recursos

Dado uma lista de propriedades e eventos, calcula quanto de cada recurso será adquirido (ou perdido) no devido dia.

A conta é feita somando o que foi produzido e consumido (este valor é negativo) e aplicando uma taxa relativa aos eventos atuais. Por exemplo:

![Tabela de Recursos e eventos](https://i.imgur.com/5wLEfAJ.png)

# Sistema de Seleção de Propriedades

Na Tela de Mapa o jogador pode selecionar as propriedades já adquiridas clicando nelas. Após o clique aparece uma pequena janela com informações relevantes como:

* Nome,
* Tipo (Mina, Floresta,etc),
* Level,
* Produção e
* Consumo.

É possível melhorar uma Propriedade (Sistema de Melhorias de Propriedades) apertando em um botão dentro desta janela.
Para a janela sumir basta clicar em qualquer lugar fora dela.


# Sistema de Melhorias de Propriedades

Cada propriedade possui um level que representa o quão eficiente é. Locais com level mais alto tendem a produzir mais e consumir numa proporção baixa.

Para melhorar uma propriedade é necessário um gasto de construção e riqueza. Toda propriedade tem level mínimo 1 e level máximo 5. A única exceção é o Castelo Principal que pode chegar até o level 10. As tabelas com os valores estão no final do documento.

# Sistema de Dias

Cada dia é um ciclo de 30 segundos no jogo. No final de cada dia são calculados as produções e os consumos.

# Sistema de Contentamento Social

Estoque de comida zerado faz o rei perder 2% de Contentamento por dia. Estoque de comida positivo faz aumentar 2% por dia. O contentamento inicial é 60%.

Chegar em contentamento menor que 40%, propriedades aleatórias param de produzir, mas continuam consumindo (uma a cada 5 dias).

Se o descontentamento for abaixo de 30% e estiver devendo mais que n dinheiro, Game Over.

# Sistema de Acontecimento

De vez em quando uma pergunta é feita para o jogador, são sempre duas respostas com consequências diferentes. Elas podem aumentar o contentamento ou diminuir, entre outras ações nos recursos. Por exemplo:

    Evento 1:

> “Senhor meu rei, sou da Vila Izaloth e estamos passando fome, pois nossas plantações foram roubadas por uma trupe de ladrões. Poderia nos dar um pouco de comida para alimentar-mos nossas famílias?”

    Sim - Perde 10 de Alimentos, ganha 1% de Contentamento

    Não - Perde 1% de Contentamento.

A partir da resposta o efeito é interpretado como um Evento. Existem respostas que podem virar Eventos contínuos.


# Sistema de Eventos

Todo evento tem uma porcentagem de chance de acontecer. Todo dia de jogo é feita uma checagem se deve ou não acontecer um evento, isto, claro, ligado à um sorteio de qual evento será. 

Entre eventos acontecem espaços dentro do intervalo de 5 e 10 dias, isso dá ao jogador um tempo para se recuperar.
Os eventos, estejam acontecendo ou já tenham passado, ficam visíveis no Menu de Eventos onde um jogador pode saber se ele está ativo, quanto tempo falta para acabar e seus efeitos.

A intensidade de um eventos é o fator que multiplica seus efeitos. Se um evento b tem intensidade 2, significa que seus efeitos tem o dobro do poder do mesmo evento b com intensidade 1.

O sistema tenta intercalar entre eventos bons e ruins. (50% de chance em cada).

# Sistema de Batalhas

Tal qual está na sessão de regras, dois lados entram em conflito e usam seus níveis para decidir quem ganha. Toda essa parte se passa em uma tela separada. Os dados são representados visualmente e aparecem sprites dos exércitos de cada lado. É uma tela bem rápida, não demora mais que 15 segundos. No final aparece um texto grande “Você ganhou” ou “Você perdeu” e volta sozinho para a tela de mapa, sem necessidade de input do jogador.

Um exército usado em uma batalha fica 7 dias sem poder atacar. O jogador pode ter mais de um exército eles podem ser de três tipos: Melee, Arqueiros e Cavalaria. 

    Melee < Arqueiro
    Arqueiro < Cavalaria
    Cavalaria < Melee.

Essa relação é relevante para o empate, que é decidido usando esta lógica.

# Sistema de Tela de Eventos e Acontecimento (Histórico)

Nesta tela são enumerados em lista todos os eventos e Acontecimentos. É possível também observar seus efeitos. Eventos ativos (com pelo menos um dia restante para encerrarem) ficam em azul, os inativos em cinza.

# Sistema de Tela de Propriedades

Nesta tela são enumeradas em lista todas as propriedades do jogador. Cada objeto da lista mostra o nome da propriedade, um ícone e seu level. Para mais detalhes sobre a mesma é necessário clicar nela.

Ao clicar abre uma janela com informações como produção/consumo e também opção de abandonar e também de melhorar. A janela some ao se clicar fora dela.

# Sistema de Abandono de Propriedades

Uma propriedade pode ser abandonada a qualquer momento. Ela deixa de aparecer no menu de Propriedades. Obviamente seus consumos e produções não são mais contabilizados no sistema. Ficam sujeitos a invasões inimigas.

# Sistema de Salvar e Carregar Estado

A cada decisão importante (batalha, abandono, melhoria, etc) o jogo salva seu estado de maneira que na próxima vez que o usuário entrar no jogo tudo continue como estava.

# Sistema de Invasões em Propriedades

Eventualmente suas propriedades podem ser invadidas por um exército inimigo. Nestes caso uma propriedade aleatória é escolhida (não podendo ser o castelo principal). Um exército inimigo é gerado e uma batalha é calculada usando isso (idêntica a uma batalha comum). Se o jogador perder a batalha a propriedade é perdida.