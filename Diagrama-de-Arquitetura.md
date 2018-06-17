|    Data    | Versão |                                         Modificação                                        |                Autor                |
|:----------:|:------:|:----------------------------------------------------------------------------------------:|:-----------------------------------:|
| 17/06/2018 | 1.0 | Escrevendo documento de arquitetura | Thalisson Barreto de Melo Silva |

# Diagrama de Arquitetura

## 1. Modelo Arquitetural

O projeto segue um modelo de arquitetura monolítica, já que todo o projeto é executado em uma mesma máquina, todas as funções do negócio estão implementadas em um único processo e a escala se dá por meio de replicação. De forma geral é a melhor maneira de se manter o projeto Gamid, pois, facilita a gerência de segurança e garante facilidade de acesso aos usuários que, para adicionar aos seus projetos, basta utilizar de forma muito semelhante a uma biblioteca, mantendo o arquivo do projeto em seu computador e utilizando as funcionalidades disponíveis.

## 2. Estilo Arquitetural
O projeto Gamid é um projeto auto suficiente e autocontido, que não necessita de terceiros para funcionar, o que caracteriza o estilo arquitetural stand-alone. O projeto é desenvolvido na linguagem JavaScript, uma linguagem muito completa criada há mais de 20 anos, e por isso, não houve necessidade de utilizar nenhum serviço externo que já não fosse proporcionado pela própria linguagem. Utilizar somente a própria linguagem também é vantajoso por motivos de segurança e manutenção, e também facilita muito o uso do serviço por terceiros.




## 3. Padrões utilizados no projeto
### 3.1. Facade
Um Facade é um objeto que provê uma interface mais simplificada para uma fração maior do código, como por exemplo, um conjunto de classes. No projeto Gamid o facade é usado para no acesso a outras classes de vital importância para o framework, essas classes são:
Graphics
Audio
Controller
Physics
Por meio da classe Gamid, o acesso às classes listadas acima é facilitado, como o mostra o diagrama.

![Facade](https://i.imgur.com/NuuEQnA.png)

[Facade](https://i.imgur.com/NuuEQnA.png)

### 3.2. Strategy
Este padrão de projeto permite a intercambiação de algoritmos já definidos. O algoritmo varia independente dos clientes que o utilizam. No Gamid o Strategy foi usado para se definir diferentes tipos de controle para o jogo, existe uma classe controle e a partir dessa classe podem ser definidos tipos de controle como teclado, joystick etc.

A representação se dá da seguinte forma:

![Strategy](https://i.imgur.com/a3vpZCo.png)

[Strategy](https://i.imgur.com/a3vpZCo.png)

### 3.3. Decorator
O decorator permite a extensão da funcionalidade de um objeto de forma flexível, agregando dinamicamente responsabilidades adicionais ao objeto. No Gamid o decorator é utilizado para estender a funcionalidade de um BaseObject(um objeto dentro do jogo). Nesse sentido podemos fazer uma classe quadrado e uma classe circulo, e o BaseObjet pode estender a funcionalidade dessas classes. A aplicação desse padrão no projeto fica mais clara visualizando o diagrama abaixo:

![Decorator](https://i.imgur.com/UozKuJW.png)

[Decorator](https://i.imgur.com/UozKuJW.png)


### 3.4. Singleton
Este padrão tem como característica garantir que uma classe tenha somente uma instância, mantendo um ponto global de acesso ao objeto. O game canvas(Tela do jogo), se encaixa perfeitamente na situação pois deste deve haver apenas uma instância que pode ter um ponto de acesso global, por isso, no Gamid, o game canvas foi implementado como um Singleton, como mostra o diagrama abaixo.

![Singleton](https://i.imgur.com/tgjq0ks.png)

[Singleton](https://i.imgur.com/tgjq0ks.png)



