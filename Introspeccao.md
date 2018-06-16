|    Data    | Versão |                                         Modificação                                        |                Autor                |
|:----------:|:------:|:----------------------------------------------------------------------------------------:|:-----------------------------------:|
| 11/06/2018 | 1.0 | Inicializa o documento explicando todos os pontos necessários | Guilherme Augusto |
| 16/06/2018 | 1.1 | Atualiza o documento com os novos requisitos elicitados | Guilherme Augusto |

# Sumário

>[1. Introdução](#1-introdução)

>[2. Resultados da Introspecção](#2-resultados-da-introspecção)
>* [2.1. O sistema deverá fornecer a capacidade de alteração de um controle existente](#21-o-sistema-deverá-fornecer-a-capacidade-de-alteração-de-um-controle-existente)
>* [2.2. O sistema deverá fornecer a capacidade do usuário executar um arquivo de áudio](#22-o-sistema-deverá-fornecer-a-capacidade-do-usuário-executar-um-arquivo-de-áudio)
>* [2.3. O sistema deverá fornecer a capacidade de pausar o áudio executado](#23-o-sistema-deverá-fornecer-a-capacidade-de-pausar-o-áudio-executado)
>* [2.4. O sistema deverá fornecer a capacidade de realizar o loop em determinado áudio](#24-o-sistema-deverá-fornecer-a-capacidade-de-realizar-o-loop-em-determinado-áudio)
>* [2.5. O sistema deve fornecer a capacidade de parar a música que está sendo executada](#25-o-sistema-deve-fornecer-a-capacidade-de-parar-a-música-que-está-sendo-executada)
>* [2.6. O sistema deve fornecer colisão para objetos default](#26-o-sistema-deve-fornecer-colisão-para-objetos-default)
>* [2.7. O sistema deve fornecer a possibilidade de colisão para a borda do Canvas](#27-o-sistema-deve-fornecer-a-possibilidade-de-colisão-para-a-borda-do-canvas)
>* [2.8. O sistema deve fornecer a possibilidade de aplicar gravidade a um objeto](#28-o-sistema-deve-fornecer-a-possibilidade-de-aplicar-gravidade-a-um-objeto)
>* [2.9. O sistema deve fornecer capacidades incrementais à objetos criados](#29-o-sistema-deve-fornecer-capacidades-incrementais-à-objetos-criados)

# 1. Introdução

&emsp;&emsp; A introspecção tem por finalidade entender quais propriedades o sistema deve possuir para que seja um sucesso. Esta demanda que o Engenheiro de Requisitos imagina o que ele gostaria, se ele tivesse que desempenhar, no nosso caso, a tarefa de criar um jogo em _Javascript_, de modo que, utilizando o _framework_ criado pelo grupo, facilite no desenvolvimento da aplicação.

&emsp;&emsp; Esta é uma técnica muito útil de ser utilizada, porém, ela é efetiva quando existe algum conhecimento devido sobre o assunto, no contexto da necessidade do _framework_ na hora da criação, ou seja, que requisitos a mais é possível elicitar para facilitar na construção de um jogo em _Javascript_. Também é importante levar em conta a experiência dos integrantes com jogos digitais, facilitando-os a elicitarem requisitos a respeito de um melhor desenvolvimento de jogos e de algo que facilitaria bastante o usuário do _framework_.

&emsp;&emsp; No contexto do projeto, toda vez que o grupo discutia em relação a elementos tratados anteriormente, tanto no aspecto de experiência de desenvolvimento quanto no de experiência de jogabilidade, percebemos elementos importantes que não visualizamos facilmente ao analisarmos nossa base abordada na observação participativa, e também elementos importantes que não enxergamos no _brainstorm_ para elicitar os requisitos essenciais.

# 2. Resultados da Introspecção

Cada história de usuário está associada consequentemente a um requisito que foi elicitado via prática da introspecção. As imagens abordadas são referentes a elementos contidos em jogos já existentes, onde foi tratada a experiência dos integrantes do grupo com tais jogos.

## 2.1. O sistema deverá fornecer a capacidade de alteração de um controle existente

A classe relacionada aos controles do framework tem como finalidade fornecer a capacidade de alteração dos elementos já inseridos, fazendo uma atualização dos elementos toda vez que houver uma solicitação para essa alteração. Vários games tratam esse tipo de funcionalidade, um exemplo a ser mencionado, pode ser o jogo _browser_ [Guitar Flash](http://guitarflash.com/index2.asp?lg=pt), onde, antes de iniciar uma música, é permitido a mudança dos controles abordados no jogo de forma fácil para os usuários.

![tela de mudança de controle - Guitar Flash](https://user-images.githubusercontent.com/26308278/41233015-7a9c9188-6d5e-11e8-92f4-c0e3eebbc141.png)

[Voltar para o início](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Introspeccao)

## 2.2. O sistema deverá fornecer a capacidade do usuário executar um arquivo de áudio

O áudio é de extrema importancia para muitos jogos, principalmente se tais envolvem uma história por trás, onde a execução de efeitos e trilhas sonoras são essenciais para criar um clima durante a gameplay do jogo, podendo mexer emocionalmente com os jogadores. Por isso, é essencial que o _framework_ facilite o upload de arquivos de áudio para que, no desenvolvimento do jogo, o desenvolvedor possa deixar o jogo mais envolvente e interativo. Um exemplo de trilha sonora que nos ajudou a pensar por esse lado da importância do áudio foi uma das trilhas sonoras do jogo [_The Last of Us_](https://pt.wikipedia.org/wiki/The_Last_of_Us).

[Trilha sonora de The Last of Us](https://www.youtube.com/watch?v=tE1DrEOmVFo)

[Voltar para o início](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Introspeccao)

## 2.3. O sistema deverá fornecer a capacidade de pausar o áudio executado

&emsp;&emsp; A necessidade de pausar o áudio é muito interessante quando existe um esquema de pausar o jogo, por exemplo. Ao pausar o jogo, a música tema pode ser pausada também, fazendo com que, ao reiniciá-lo, a musica continue do momento onde ela foi pausada. Um exemplo é o jogo do Super Mario Maker, onde, quando o jogador pausa durante o progresso de uma fase, a música para e, caso ele volte ao jogo, a música toca a partir de onde ela foi pausada.

[Voltar para o início](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Introspeccao)

## 2.4. O sistema deverá fornecer a capacidade de realizar o loop em determinado áudio

&emsp;&emsp; Muitas vezes, em jogos simples, existe a necessidade de realizar o loop de músicas para elas tocarem sempre durante determinado momento da _gameplay_, como durante uma fase no mário. Mas uma música não prevê quanto tempo demora para o jogador realizar até o fim da fase ou até o fim da cena do jogo. Logo, é necessário uma funcionalidade para permitir que o áudio seja rodado em looping.

[Voltar para o início](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Introspeccao)

## 2.5. O sistema deve fornecer a capacidade de parar a música que está sendo executada

&emsp;&emsp; Caso exista a necessidade de pausar a música para começar outra, como um esquema de transição de músicas, é preciso um método que auxilie o usuário a realizar essa ação. Um exemplo disso, é quando, no Mário, o jogador acaba encostando em um monstro, perdendo a vida. Nesse momento, o jogo para a música principal, que roda como música de fundo do mapa, e inicia a música de game over. Logo, quando inicia novamente a música principal, ela volta ao início, não continuando na parte onde a música foi pausada.

[Voltar para o início](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Introspeccao)

## 2.6. O sistema deve fornecer colisão para objetos default

&emsp;&emsp; Como em jogos do estilo Tetris ou Pong, a colisão é muito importante para os objetos não se chocarem. Um exemplo seria o Tetris, que trata colisão sem elasticidade, fazendo com que somente o objeto não atravesse o outro.

![Tetris exemplo](https://pt.wikipedia.org/wiki/Ficheiro:Emacs_Tetris_vector_based_detail.svg)

[Voltar para o início](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Introspeccao)

## 2.7. O sistema deve fornecer a possibilidade de colisão para a borda do Canvas

&emsp;&emsp; A partir da análise dos participantes de nosso grupo que tiveram alguma experiência com criação de jogos 2D, a necessidade de colisão com as bordas é de extrema importância para determinado tipo de jogo, pois, para jogos simples como _Snake_, por exemplo, é preciso que o personagem não ultrapasse a parte de baixo do mapa ou a parte de cima, logo, permitindo a colisão do personagem com esses elementos.

![Snake game](https://tecdica.com.br/wp-content/uploads/2017/10/Jogo-da-cobrinha-Snake.jpg)

[Voltar para o início](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Introspeccao)

## 2.8. O sistema deve fornecer a possibilidade de aplicar gravidade a um objeto

&emsp;&emsp; A gravidade é bem aplicável em jogos de plataforma para não permitir que o personagem fique sobrevoando no jogo entre outros exemplos. Como no jogo do Mário que, ao realizar o comando de pulo, ele atua com a forma do pulo do Mário relacionando com a gravidade definida pelo mapa, assim, o Mário vai para o alto e desce de acordo com a gravidade e com os fatores relacionados ao Mário.

![Mario Pulando](https://cache.olhardigital.com.br/uploads/acervo_imagens/2016/07/20160708131015_660_420.jpg)

[Voltar para o início](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Introspeccao)

## 2.9. O sistema deve fornecer capacidades incrementais à objetos criados

&emsp;&emsp; Um objeto criado deve possuir a possibilidade de receber várias capacidades, como a de ter física ou não ter (um fantasma, por exemplo), ou de ter controle ou não (caso ele seja um simples objeto de decoração que possa ser colidível). Em vista disso, foi elicitado este requisito com o incremento da aplicação do padrão de projeto chamado Decorator, que decora um objeto com várias características.

[Voltar para o início](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Introspeccao)
