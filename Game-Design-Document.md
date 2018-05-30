# Regras básicas

Kingdom é um jogo de gerenciamento de propriedades. O jogador controla um rei que começa seu reinado com apenas:

* um castelo simples, 
* uma mina,
* uma fazenda,
* uma floresta e 
* um exército.

Cada um dos itens citado é chamado de propriedade e aparece na tela de propriedades do jogador.
Cada propriedade dá a cada trinta segundos algum recurso para o rei. Os recursos são:

* riqueza,
* construção e
* alimentos.

Uma floresta, por exemplo, retorna construção e alimentos. Uma mina retorna construção e riqueza. Uma fazenda dá alimento e riqueza.

Cada propriedade possui níveis. A cada nível ela fornece mais recursos.

Um rei pode ter também exércitos. Eles consomem comida, mas são essenciais para domínio de propriedades alheias. Para dominar uma propriedade, você deve ter alguma adjacente a ela já desbloqueada e também derrotar os exércitos que estão de tocaia.

Batalhas de exército são tiradas no estilo WAR, sendo que o nível do exército é o número de dados a ser lançado.

# Menu de Propriedades

No menu de propriedades é possível ver a lista de todas as suas propriedades. Note que cada uma tem uma produção (P), um custo (C) e também um Level. É importante saber que quando o level aumenta, a produção melhora, mas também os custos crescem, mas não numa taxa tão alta.

É possível também entrar no modo de edição para abandonar propriedades ou melhorá-las.

# Menu de Mapa

No menu de mapa é possível ver todas as suas propriedades como estão linkadas. É possível dar scroll no ambiente e olhar as áreas ao redor. Ao clicar numa propriedade é possível ver informações sobre a mesma em uma pequena janela, abandoná-las ou até mesmo melhorá-las (aumentar de level).

# Acontecimentos

De vez em quando uma pergunta é feita para o jogador, são sempre duas respostas com consequências diferentes. Elas podem aumentar o contentamento ou diminuir, entre outras ações nos recursos. São introduzidas de maneira a gerar uma narrativa.

# Eventos
## Instantâneos

Eventos acontecem aleatoriamente e afetam seus recursos. Eles aparecem em janelas sempre no passar de dias.

     Ex.: Peste Negra - Perder 25% da comida.

## Temporários

Eventos que acontecem durante **n** dias e interferem na produção de recursos e também possivelmente no consumo.

    Ex.: Seca - Produção de comida diminui 30% - Dura 30 dias

# Menu de Eventos e Acontecimentos

No menu de eventos existe um contador (em dias) para o final dos eventos em aberto e também um histórico dos eventos que já terminaram.

Ao clicar em um evento aparece uma descrição com seu efeito, um texto explicativo e a duração restante.

Neste menu também constam os Acontecimentos com a resposta do jogador e o efeito relacionado.

# Dias

A cada trinta segundos passa um dia no jogo. No início de todo dia o jogador coleta os recursos produzidos e perde os consumidos.


# Batalhas

Batalhas existem para conquistar territórios. Algumas vezes o território pode estar desocupado e não ser necessário confronto. Outros momentos um exercício pode estar no local e pronto para combate.

Numa batalha estão envolvidos dois exércitos, A e B. O exército atacante A possui level a e o exército defensor level b.

O exército A gira a dados. O exército B gira b dados.

    Se a <= b: separa-se de cada lado os a maiores valores.
    Se b <= a: separa-se de cada lado os b maiores valores.

Compara-se os valores começando pelos maiores: maior de A vs maior de B. Segundo maior de A vs segundo maior de B e assim por diante.

A cada comparação existe um resultado que diz que lado ganhou. Lado A ou lado B. O lado que ganhar mais vezes é o vencedor. Em casos de empate o vitorioso é o defensor.