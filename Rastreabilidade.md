# Histórico de Revisão

|    Data    | Versão | Modificação  | Autor |
|:----------:|:------:|:-----------------------------------------:|:-----------------------------------:|
| 16/06/2018 | 1.0 | Cria a primeira versão do documento. | Guilherme Lacerda |
| 17/06/2018 | 1.1 | Adiciona os requistos na matriz e sua rastreabilidade. | Guilherme Lacerda |


***

# Sumário

>[1. Introdução](#1-introdução)

>[2. Requisitos](#2-requisitos)

>[3. Matriz de Rastreabilidade](#3-matriz-de-rastreabilidade)

# 1. Introdução 

Uma característica de sistemas nos quais requisitos são claramente ligados às suas fontes, bem como os artefatos criados durante o ciclo de vida de desenvolvimento do sistema. Lembrando que a criação desses artefatos é orientada à própria _baseline_ de requisitos.

Um elo é estabelecido entre as mudanças realizadas diante das necessidades dos usuários e a evolução dos sistemas de computação, estabelecendo-se uma base para o gerenciamento do conhecimento organizacional.

![introducao_prerastreabilidade](https://user-images.githubusercontent.com/18387694/32671460-a87f732c-c62e-11e7-82d8-ebc9241ee328.png)

Rastreabilidade não é apenas um fator que auxilia a gerência dos requisitos. Adicionalmente, rastreabilidade pode ser vista como um fator que auxilia a **GERÊNCIA DA QUALIDADE**.

Existem várias ferramentas e propostas disponíveis na literatura. A mais utilizada é a matriz de rastreabilidade. Ferramentas e planilhas procuram auxiliar na elaboração e no preenchimento dessas matrizes.

Uma matriz de rastreabilidade pode ser tão complexa quanto se queira. Muitas informações podem ser registradas em uma matriz de rastreabilidade. Em resumo, uma boa matriz de rastreabilidade deverá manter os elos das fontes de informações aos casos de teste...


> _REQUISITOS NÃO PODEM SER EFETIVAMENTE GERENCIADOS SEM RASTREABILIDADE_

# 2. [Requisitos](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Elicitacao-de-Requisitos)

| ID | REQUISITO |
|:------:|:---------:|
| RQ1 | O usuário deve ser capaz de criar um canvas com suas respectivas dimensões e atributos. |
| RQ2 | O usuário deve ser capaz de criar objetos com base no BaseObject | 
| RQ3 | O usuário deve ser capaz de criar controles para a interação com cada objetos | 
| RQ4 | O usuário deve ser capaz de criar e editar físicas para interagir com o objeto e com o canvas |
| RQ5 | O Sistema deve ser capaz de simular o tempo da aplicação |
| RQ6 | O sistema deve fornecer uma classe de acesso às outras classes |
| RQ7 | O sistema deve fornecer ao usuário uma física já implementada | 
| RQ8 | O sistema deverá fornecer uma classe que desenhará todos os objetos que necessitarão ser renderizados | 
| RQ9 | O sistema deverá fornecer a capacidade do usuário executar um arquivo de áudio | 
| RQ10 | O sistema deverá fornecer a capacidade de pausar o áudio executado |
| RQ11 | O sistema deverá fornecer a capacidade de realizar o loop em determinado áudio |
| RQ12 | O sistema deve fornecer a capacidade de parar a música que está sendo executada | 
| RQ13 | O sistema deve fornecer colisão para objetos default | 
| RQ14 | O sistema deve fornecer a possibilidade de colisão para a borda do Canvas |
| RQ15 | O sistema deve fornecer a possibilidade de aplicar gravidade a um objeto |
| RQ16 | O sistema deve fornecer a possibilidade de permitir a alteração de um controle existente |
| RQ17 | O sistema deve fornecer capacidades incrementais à objetos criados | 

# 3. Matriz de Rastreabilidade

A matriz de rastreabilidade sugerida tem o rastro desde o ínicio da elicitação, passando pela elicitação e priorização, até o final, a implementação. A qual está descrita via _Sprints_ realizadas e _issues_ associadas às atividades planejadas.

A partir da matriz há a possibilidade de encontrar problemas no projeto. Em caso de conclusão antecipada de atividades que possuam baixa atividade, e até mesmo de atividades não concluídas. 


| ID | TÉCNICA DE ELICITAÇÃO | MoSCoW | _FIRST THING FIRST | _SPRINT_ | _ISSUE_ | I* | NFR |
|:---:|:----:|:----:|:-----:|:----:|:---:|:---:|:---:|
| RQ1 |  [Observação Participativa](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Observacao-Participativa) |_Must Have_|5,07|[0](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Sprint-0)|[#8](https://github.com/Desenho-1-2018-G-6/gamid/issues/8), [#9](https://github.com/Desenho-1-2018-G-6/gamid/issues/9) e [#19](https://github.com/Desenho-1-2018-G-6/gamid/issues/19) |- |- |
| RQ2 |  [Observação Participativa](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Observacao-Participativa) | _Must Have_| 3,24 | [0](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Sprint-0) | [#5](https://github.com/Desenho-1-2018-G-6/gamid/issues/5), [#10](https://github.com/Desenho-1-2018-G-6/gamid/issues/10) e [#11](https://github.com/Desenho-1-2018-G-6/gamid/issues/11)| - | - |
| RQ3 |   [Observação Participativa](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Observacao-Participativa) & [Brainstorm](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Brainstorm) | _Must Have_| 2,01 | [0](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Sprint-0) | [#12](https://github.com/Desenho-1-2018-G-6/gamid/issues/12) e [#13](https://github.com/Desenho-1-2018-G-6/gamid/issues/13)| - | - |
| RQ4 |   [Observação Participativa](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Observacao-Participativa) & [Brainstorm](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Brainstorm) | _Should Have_| 1,30 | [1](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Sprint-1) | [#14](https://github.com/Desenho-1-2018-G-6/gamid/issues/14)| - | - |
| RQ5 |   [Observação Participativa](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Observacao-Participativa) & [Brainstorm](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Brainstorm) | _Must Have_| 3,41 | [0](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Sprint-0) | [#4](https://github.com/Desenho-1-2018-G-6/gamid/issues/4) e [#16](https://github.com/Desenho-1-2018-G-6/gamid/issues/16)| - | - |
| RQ6 | [Brainstorm](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Brainstorm) | _Should Have_| 4,70 | [0](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Sprint-0) | [#17](https://github.com/Desenho-1-2018-G-6/gamid/issues/17)| - | - |
| RQ7 |   [Observação Participativa](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Observacao-Participativa) & [Brainstorm](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Brainstorm) | _Must Have_| 1,30 | [2](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Sprint-2) | [#18](https://github.com/Desenho-1-2018-G-6/gamid/issues/18) | - | - |
| RQ8 |   [Observação Participativa](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Observacao-Participativa) & [Brainstorm](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Brainstorm) | _Must Have_| 3,16 | [0](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Sprint-0) | [#19](https://github.com/Desenho-1-2018-G-6/gamid/issues/19) | - | - |
| RQ9 |   [Observação Participativa](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Observacao-Participativa) & [Introspecção](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Introspeccao) | _Should Have_| 3,27 | [2](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Sprint-2) | [#21](https://github.com/Desenho-1-2018-G-6/gamid/issues/21) | - | - |
| RQ10 |  [Observação Participativa](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Observacao-Participativa) & [Introspecção](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Introspeccao) | _Should Have_| 3,27 | [2](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Sprint-2) | [#22](https://github.com/Desenho-1-2018-G-6/gamid/issues/22) | - | - |
| RQ11 |  [Observação Participativa](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Observacao-Participativa) & [Introspecção](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Introspeccao) | _Could Have_| 1,63 | [2](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Sprint-2) | [#23](https://github.com/Desenho-1-2018-G-6/gamid/issues/23) | - | - |
| RQ12 |  [Observação Participativa](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Observacao-Participativa) & [Introspecção](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Introspeccao) | _Should Have_| 2,15 | [2](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Sprint-2) | [#24](https://github.com/Desenho-1-2018-G-6/gamid/issues/24) | - | - |
| RQ13 |  [Observação Participativa](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Observacao-Participativa) & [Introspecção](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Introspeccao) | _Must Have_| 1,55 | [2](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Sprint-2) | [#25](https://github.com/Desenho-1-2018-G-6/gamid/issues/25) | - | - |
| RQ14 |  [Observação Participativa](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Observacao-Participativa) & [Introspecção](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Introspeccao) | _Could Have_| 0,89 | [2](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Sprint-2) | [#26](https://github.com/Desenho-1-2018-G-6/gamid/issues/26) | - | - |
| RQ15 |  [Observação Participativa](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Observacao-Participativa) & [Introspecção](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Introspeccao) | _Should Have_| 1,88 | - | [#27](https://github.com/Desenho-1-2018-G-6/gamid/issues/27) | - | - |
| RQ16 |  [Observação Participativa](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Observacao-Participativa) & [Introspecção](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Introspeccao) | _Should Have_| 2,67 | [1](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Sprint-1) | [#28](https://github.com/Desenho-1-2018-G-6/gamid/issues/28) | - | - |
| RQ17 |   [Observação Participativa](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Observacao-Participativa), [Brainstorm](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Brainstorm) & [Introspecção](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Introspeccao) | _Must Have_| 2,93 | [1](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Sprint-1) | [#29](https://github.com/Desenho-1-2018-G-6/gamid/issues/29) | - | - |

