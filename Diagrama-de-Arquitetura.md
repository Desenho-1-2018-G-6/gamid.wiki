|    Data    | Versão |                                         Modificação                                        |                Autor                |
|:----------:|:------:|:----------------------------------------------------------------------------------------:|:-----------------------------------:|
| 16/06/2018 | 1.0 | Escrevendo documento de arquitetura | Thalisson Barreto de Melo Silva, Lucas Martins |
| 17/06/2018 | 2.0 | Adicionando Diagrama de Pacotes | Thalisson Barreto de Melo Silva, Lucas Martins |
| 17/06/2018 | 3.0 | Detalhamento do Framework | Thalisson Barreto de Melo Silva, Lucas Martins |
# Sumário

>[1. Introdução](#1-introdução)

>[2. Representação da Arquitetura](#2-representação-da-arquitetura)

>[3. Metas e Restrições de Arquitetura](#3-metas-e-restrições-de-arquitetura)

>[4. Visão e Casos de Uso](#4-visão-de-casos-de-uso)

>[5. Visão Lógica](#5-visão-lógica)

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

![diagrama-de-classes](https://i.imgur.com/NeOJ9IW.jpg)


[Clique para ver o diagrama em detalhes](https://i.imgur.com/NeOJ9IW.jpg)

# 5. Detalhamento do _Framework_

# 6. Padrões de Projeto Utilizados

## 6.1. Facade
Um Facade é um objeto que provê uma interface mais simplificada para uma fração maior do código, como por exemplo, um conjunto de classes. 
No projeto _Gamid_ o facade é usado para no acesso à outras classes de vital importância para o framework, essas classes são:

* Graphics
* Audio
* Controller
* Physics

Por meio da classe _Gamid_, o acesso às classes listadas acima é facilitado, como o mostra o diagrama.

![Facade](https://i.imgur.com/NuuEQnA.png)

[Facade](https://i.imgur.com/NuuEQnA.png)

## 6.2. Strategy
Este padrão de projeto permite a intercambiação de algoritmos já definidos. O algoritmo varia independente dos clientes que o utilizam. 
No _Gamid_ o _Strategy_ foi usado para se definir diferentes tipos de controle para o jogo, existe uma classe controle e a partir dessa 
classe podem ser definidos tipos de controle como teclado, joystick etc.

A representação se dá da seguinte forma:

![Strategy](https://i.imgur.com/a3vpZCo.png)

[Strategy](https://i.imgur.com/a3vpZCo.png)

## 6.3. Decorator
O decorator permite a extensão da funcionalidade de um objeto de forma flexível, agregando dinamicamente responsabilidades adicionais 
ao objeto. No Gamid o decorator é utilizado para estender a funcionalidade de um BaseObject(um objeto dentro do jogo). Nesse sentido 
podemos fazer uma classe quadrado e uma classe circulo, e o BaseObjet pode estender a funcionalidade dessas classes. A aplicação desse 
padrão no projeto fica mais clara visualizando o diagrama abaixo:

![Decorator](https://i.imgur.com/UozKuJW.png)

[Decorator](https://i.imgur.com/UozKuJW.png)


## 6.4. Singleton
Este padrão tem como característica garantir que uma classe tenha somente uma instância, mantendo um ponto global de acesso ao objeto. 
O game canvas(Tela do jogo), se encaixa perfeitamente na situação pois deste deve haver apenas uma instância que pode ter um ponto de 
acesso global, por isso, no Gamid, o game canvas foi implementado como um Singleton, como mostra o diagrama abaixo.

![Singleton](https://i.imgur.com/tgjq0ks.png)

[Singleton](https://i.imgur.com/tgjq0ks.png)

