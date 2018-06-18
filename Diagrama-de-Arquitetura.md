|    Data    | Versão |                                         Modificação                                        |                Autor                |
|:----------:|:------:|:----------------------------------------------------------------------------------------:|:-----------------------------------:|
| 16/06/2018 | 1.0 | Escrevendo documento de arquitetura | Thalisson Barreto de Melo Silva, Lucas Martins |
| 17/06/2018 | 2.0 | Adicionando Diagrama de Pacotes | Thalisson Barreto de Melo Silva, Lucas Martins |
| 17/06/2018 | 3.0 | Detalhamento do Framework | Thalisson Barreto de Melo Silva, Lucas Martins |
# Sumário

>[1. Introdução](#1-introdução)

>[2. Modelo Arquitetural](#2-modelo-arquitetural)

>[3. Estilo Arquitetural](#3-estilo-arquitetural)

>[4. Visão Lógica](#4-visão-lógica)

>[5. Detalhamento do _Framework_](#5-detalhamento-do-framework)

>[6. Padrões de Projeto Utilizados](#6-padrões-de-projeto-utilizados)

------------------------------------

# 1. Introdução

O objetivo desse documento é apresentar e detalhar a arquitetura que será utilizada na plataforma _Gamid_. Dessa maneira, 
visa-se atingir um entendimento mútuo entre os desenvolvedores do projeto, de forma que seja entendida a estrutura utilizada 
para desenvolver o _software_, além das consequências que a escolha de tal arquitetura implica.

## 1.1. Finalidade

Este documento visa estabelecer de forma clara as especificidades sobre as decisões arquiteturais para que as consequências 
diminuam os riscos e que todo o time consiga evoluir e manter o _software_. O desenvolvedor que ler esse documento obterá 
uma visão geral de como esse _software_ está estruturado, assim como os casos de uso abordados.

## 1.2. Escopo

O _Gamid_ é um _framework_ que visa facilitar a criação de jogos feitos em Javascript, reduzindo a dificuldade e 
simplificando o processo de desenvolvimento por meio de de métodos que criam objetos, definem físicas, correlacionam controles,
e fornecem uma série de propriedades disponíveis para o cliente _on-demand_.


# 2. Modelo Arquitetural

O projeto segue um modelo de arquitetura monolítica, já que todo o projeto é executado em uma mesma máquina, 
todas as funções do negócio estão implementadas em um único processo e a escala se dá por meio de replicação. 
De forma geral é a melhor maneira de se manter o projeto _Gamid_, pois, facilita a gerência de segurança e garante 
facilidade de acesso aos usuários que, para adicionar aos seus projetos, basta utilizar de forma muito semelhante 
a uma biblioteca, mantendo o arquivo do projeto em seu computador e utilizando as funcionalidades disponíveis.



# 3. Estilo Arquitetural

O projeto Gamid é um projeto auto suficiente e autocontido, que não necessita de terceiros para funcionar, o que caracteriza o 
estilo arquitetural _stand-alone_. O projeto é desenvolvido na linguagem JavaScript, uma linguagem muito completa, criada há mais 
de 20 anos, e por isso, não houve necessidade de utilizar nenhum serviço externo, que já não fosse proporcionado pela própria 
linguagem. Utilizar somente a própria linguagem também é vantajoso por motivos de segurança e manutenção, e também facilita muito 
o uso do serviço por terceiros. Estes fatores, somados à simplicidade da arquitetura, torna a aplicação do estilo _stand-alone_ 
perfeita neste contexto.

# 4. Visão Lógica

### 4.1. Diagrama de Pacotes

![diagrama de pacotes](https://i.imgur.com/A36Zftt.jpg)


[Clique para ver o diagrama em detalhes](https://i.imgur.com/A36Zftt.jpg)

### 4.2. Diagrama de Classes

![diagrama-de-classes](https://i.imgur.com/979pTME.jpg)


[Clique para ver o diagrama em detalhes](https://i.imgur.com/979pTME.jpg)

# 5. Detalhamento do _Framework_

O _Gamid_ é um _framework_, ou seja, um sistema altamente reutilizável, que visa fornecer soluções para um determinado domínio, de modo
abstrato e com um grande potencial de especialização.

Este _framework_ é da modalidade *Caixa Cinza*, onde são fornecidos tanto _Hot-Spots_ quanto _Frozen-Spots_.

## 5.1. _Hot-Spots_

Os _Hot-Spots_ são partes mais genéricas e flexíveis do _framework_. Elas são projetadas com o objetivo de possibilitar sua adaptação, geralmente 
por meio da herança de classes, ou implementação de interfaces, de modo a suprir necessidades específicas da aplicação. Os _Hot-Spots_ 
fornecidos pelo _Gamid_ são:

* _BaseObject_: Classse que provê as características básicas de um objeto do jogo. Ela pode ser extendida e personalizada para a criação de 
diferentes tipos de elemento de jogos, sejam eles simples como quadrados (implementado na classe _Square_) e círculos, ou complexos como 
personagens, paisagens e construções;

* _Physics_: Classe que fornece a implementação básica para características físicas de um objeto, como gravidade, colisões (como implementado 
na classe _SquareCollision_), entre outras propriedades;

* _Controller_: Classe que permite a interface do jogador com um objeto no jogo. Permite a criação de controles utilizando diferentes dispositivos 
como teclados (como implementado na classe _Keyboard_), joysticks, sistemas detectores de movimento, etc.

## 5.2. _Frozen-Spots_

Os _Frozen-Spots_ são estruturas mais "engessadas" do sistema, que fornecem serviços e funções fixos e bem definidos, que podem ser usados
pelo cliente em sua aplicação. Os _Frozen-Spots_ fornecidos pelo _Gamid_ são:

* _Graphics_: Interface que permite a interação com elementos gráficos do _framework;
* _Gamid_: Interface que permite ao usuário o acesso às diversas classes do sistema; 
* _Canvas_: Componente que fornece funcionalidades referentes à tela do jogo;
* _Square_: Um tipo de _BaseObject_ já implementado e pronto para uso fornecido pelo _Gamid_;
* _Audio_: Componente que fornece funcionalidades referentes aos efeitos sonoros de um objeto do jogo;
* _SquareCollision_: Um tipo de característica física (classe _Physics_) já implementado e pronto para uso fornecido pelo _Gamid_;
* _Keyboard_: Suporte de controle de um objeto do jogo (classe _Controller_), por meio de um teclado, já implementado e pronto para 
uso fornecido pelo _Gamid_;


# 6. Padrões de Projeto Utilizados

## 6.1. Facade
Um _Facade_ é um objeto que provê uma interface mais simplificada para uma fração maior do código, como por exemplo, um conjunto de classes. 
Neste projeto, o _facade_ é usado na classe _gamid_ para no acesso à outras classes de vital importância para o framework, essas classes são:

* Graphics
* Audio
* Controller
* Physics

Além disso, a própria classe _Graphics_ é um _facade_, que facilita a interface das classes _baseObject_ e _Canvas_ com o sistema.
Esta abordagem de múltiplas _facades_ visa assegurar um melhor desempenho para o sistema. 


## 6.2. Strategy
Este padrão de projeto permite a intercambiação de algoritmos já definidos. O algoritmo varia independente dos clientes que o utilizam. 
No _Gamid_ o _Strategy_ foi utilizado na modelagem de três módulos do sistema:

* Na definição de diferentes tipos de controle para o jogo, onde existe a classe _Controller_, e a partir desta podem ser definidos diferentes
tipos de controle, compo por exemplo a classe _Keyboard_, já fornecida no sistema, e outros controles implementados pelo usuário;

* Na definição da física do jogo, por meio da classe _Physics_, que funciona de modo semelhante à modelagem citada acima, onde já existe uma
estratégia implementada (classe _SquareCollision), e há a possibilidade da implementação de diversas outras pelo clente;

* E na definição de um _BaseObject_, onde também existe uma estratégia já implementada, um objeto _Square_, e o usuário pode criar diversos
outros tipos de objeto.

## 6.3. Decorator
O _Decorator_ permite a extensão da funcionalidade de um objeto de forma flexível, agregando dinamicamente responsabilidades adicionais 
ao objeto. No sistema, um _BaseObject_ pode receber dinâmicamente uma série de características, o que provê ao cliente uma grande 
flexibilidade na criação de objetos no jogo. Estas características são atribuídas por meio da classe _BaseObjectDecorator_, e podem ser 
o suporte à audio (classe _Audio_), características físicas (classe _Physics) e a atribuição de controles do jogador(classe _Controller_).

## 6.4. Singleton
Este padrão tem como característica garantir que uma classe tenha somente uma instância, mantendo um ponto global de acesso ao objeto. 
A classe _Canvas_ (Tela do jogo), se encaixa perfeitamente na situação, pois deste deve haver apenas uma instância que pode ter um ponto de 
acesso global, por isso foi implementado como um Singleton.

