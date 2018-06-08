|    Data    | Versão |                                         Modificação                                        |                Autor                |
|:----------:|:------:|:----------------------------------------------------------------------------------------:|:-----------------------------------:|
| 02/06/2018 | 1.0 | Inicializa o documento explicando todos os pontos necessários | Guilherme Lacerda e Guilherme Augusto |
| 08/06/2018 | 1.1 | Adiciona sumário corretamente | Guilherme Lacerda e Guilherme Augusto |

# Sumário

>[1. Introdução](#1-introdução)

>[2. Resultados da Observação Participativa](#2-resultados-da-observação-participativa)
>* [2.1 O sistema deve fornecer um time base para o funcionamento normal das outras features](#21-o-sistema-deve-fornecer-um-time-base-para-o-funcionamento-normal-das-outras-features)
>* [2.2 O sistema deverá fornecer uma classe que desenhará todos os objetos que necessitarão ser renderizados](#22-o-sistema-deverá-fornecer-uma-classe-que-desenhará-todos-os-objetos-que-necessitarão-ser-renderizados)
>* [2.3 O usuário deve ser capaz de configurar um canvas](#23-o-usuário-deve-ser-capaz-de-configurar-um-canvas)
>* [2.4 O usuário deve ser capaz de criar e configurar diferentes BaseObjects](#24-o-usuário-deve-ser-capaz-de-criar-e-configurar-diferentes-baseobjects)
>* [2.5 O sistema deve fornecer ao usuário uma física já implementada](#25-o-sistema-deve-fornecer-ao-usuário-uma-física-já-implementada)
>* [2.6 O usuário deve ser capaz de criar e configurar diferentes Controladores](#26-o-usuário-deve-ser-capaz-de-criar-e-configurar-diferentes-controladores)
>* [2.7 O sistema deve fornecer uma classe de acesso às outras classes](#27-o-sistema-deve-fornecer-uma-classe-de-acesso-às-outras-classes)


# 1. Introdução

&emsp;&emsp; A técnica da observação participativa se baseia em uma análise e um estudo feito pelo Engenheiro de _Software_ para conseguir elicitar os requisitos com base na imersão em outras plataformas.

&emsp;&emsp; Sabendo que _frameworks_ já tem um padrão bem definido de requisitos e de funcionalidades já implementadas para auxiliar ao máximo o usuário. Assim decidimos por utilizar desta técnica para identificar o máximo de requisitos possíveis utilizando-se de base outros _frameworks_.

&emsp;&emsp; Deste modo cada integrante do grupo ficou responsável por pesquisar plataformas que se assemelha com a ideia do nosso projeto para que pudesse entender mais o funcionamento do produto que entrará em fase de desenvolvimento.

&emsp;&emsp; Partindo da análise das funciondalidades testadas conseguimos levantar requisitos suficientes para compor o nosso projeto. Todas as funcionalidades utilizadas foram analisadas e algumas adaptadas para melhor se adequar ao nosso escopo de projeto e escopo de linguagem, javascript.

# 2. Resultados da Observação Participativa

Cada história de usuário está associada consequentemente a um requisito que foi elicitado via prática da observação participativa. As imagens são referentes à observação de um _framework_ e foram utilizadas como base para nossa técnica de elicitação

Nós usamos o _framework_ **löve 2d**, feito na linguagem **lua**, para a análise e identificação de requisitos voltados para os usuários e para o _core_ do código. Segue abaixo a imagem referente ao _framework_.  

![screenshot from 2018-06-08 15-39-31](https://user-images.githubusercontent.com/26297247/41175782-9879e8bc-6b34-11e8-9ed1-154f65752d52.png)

## 2.1 O sistema deve fornecer um _time_ base para o funcionamento normal das outras features

A funcionalidade de _time_ nos fornece a taxa de atualização de quadros por segundo (FPS), além de auxiliar no _loop_ do jogo, utilizando do _update_ do canvas e do tempo de jogo para identificação de certas falhas.

![screenshot from 2018-06-08 16-02-52](https://user-images.githubusercontent.com/26297247/41176153-c8864892-6b35-11e8-9fa4-aa79909fc505.png)

![screenshot from 2018-06-08 16-05-10](https://user-images.githubusercontent.com/26297247/41176156-c9a6e826-6b35-11e8-91c8-fc82d0e63880.png)

![screenshot from 2018-06-08 16-05-24](https://user-images.githubusercontent.com/26297247/41176174-daf91f04-6b35-11e8-8926-4ef2eabb86f6.png)

[Voltar para o início](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Observacao-Participativa)

## 2.2 O sistema deverá fornecer uma classe que desenhará todos os objetos que necessitarão ser renderizados

Temos primeiramente uma classe com a responsabilidade de desenhar linhas, shapes, e tudo que será renderizado na tela do cliente, chamada de "_graphics_".

Optamos por primeiramente desenvolver o canvas, que é a base para um jogo 2d e de plataforma.

Em segundo lugar, escolhemos desenvolver a base para os objetos.

![screenshot from 2018-06-08 16-09-06](https://user-images.githubusercontent.com/26297247/41176408-9ff250aa-6b36-11e8-8018-ccd359def868.png)

![screenshot from 2018-06-08 16-09-44](https://user-images.githubusercontent.com/26297247/41176413-a54a25a0-6b36-11e8-88ab-6580cc7057a5.png)

[Voltar para o início](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Observacao-Participativa)


## 2.3 O usuário deve ser capaz de configurar um canvas

A partir da classe "graphics" o usuário será capaz de criar um canvas que nada mais é do que a área a qual o jogo irá funcionar. Dentro dela que os objetos serão criados e renderizados. Com seu limite definido pelo usuário.

![screenshot from 2018-06-08 16-14-18](https://user-images.githubusercontent.com/26297247/41176514-1341135c-6b37-11e8-9d8f-9018f66979fe.png)

![screenshot from 2018-06-08 16-14-34](https://user-images.githubusercontent.com/26297247/41176516-14883e0c-6b37-11e8-9ba0-72cbb7ec379b.png)

[Voltar para o início](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Observacao-Participativa)

## 2.4 O usuário deve ser capaz de criar e configurar diferentes BaseObjects

Além da criação do Canvas, o usuário poderá implementar diferentes tipos de objetos, que inicialmente serão geométricos. A base dos objetos será criada pelo próprio _framework_ e que poderão ser criadas outas instâncias e estratégias pelos próprios usuários.

![screenshot from 2018-06-08 16-17-49](https://user-images.githubusercontent.com/26297247/41176626-877d3aac-6b37-11e8-8531-a3e1eb7282ba.png)

[Voltar para o início](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Observacao-Participativa)

## 2.5 O sistema deve fornecer ao usuário uma física já implementada

A física será fornecida para ser usada pelo usuário. Ela será implementada para todos os BaseObjects. O usuário escolherá usá-la ou não em cada objeto.
Ela fornecerá física de colisão, de gravidade, dentre outras.

![screenshot from 2018-06-08 16-20-11](https://user-images.githubusercontent.com/26297247/41176778-20073412-6b38-11e8-8921-31c0714c7602.png)

[Voltar para o início](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Observacao-Participativa)


## 2.6 O usuário deve ser capaz de criar e configurar diferentes Controladores

Para a interação de um jogador com o jogos implementados com o nosso _framework_ iremos disponibilizar uma interação básica via teclado. O usuário poderá implementar outros novos tipos de interação.

Resolvemos então criar uma classe chamada "Controller" que será a classe pai para as outras que a utilizarão para sobrescrever seus métodos e especificar em determinada área, tais como keyboard, joystick, dentre outros.

Usaremos de algumas ações básicas que são voltadas para a idéia do nosso _framework_, tais como key Up e Down.

![screenshot from 2018-06-08 16-35-42](https://user-images.githubusercontent.com/26297247/41177336-06456ff6-6b3a-11e8-94c9-839abed49106.png)

[Voltar para o início](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Observacao-Participativa)

## 2.7 O sistema deve fornecer uma classe de acesso às outras classes

Para o usuário utilizar das outras funcionalidades do _framework_ ele poderá usar uma classe de acesso. Como podemos ver na imagem que se utiliza da "love.function". O primeiro argumento "love" é uma classe de fachada utilizada para acessar as outras funcionalidades.

![screenshot from 2018-06-08 16-39-12](https://user-images.githubusercontent.com/26297247/41177447-8683acdc-6b3a-11e8-9c7a-edc71e2bb2e6.png)

[Voltar para o início](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Observacao-Participativa)
