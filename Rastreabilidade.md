# Histórico de Revisão

|    Data    | Versão | Modificação  | Autor |
|:----------:|:------:|:-----------------------------------------:|:-----------------------------------:|
| 16/06/2018 | 1.0 | Cria a primeira versão do documento. | Guilherme Lacerda |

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

| ID | TÉCNICA DE ELICITAÇÃO | MoSCoW | First Thing First | Sprint | _Issue_| I* | NFR |
|:---:|:----:|:----:|:-----:|:----:|:---:|:---:|:---:|
| RQ1 |  [Observação Participativa](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Observacao-Participativa) |_Must Have_|5,07|[0](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Sprint-0)|[#8](https://github.com/Desenho-1-2018-G-6/gamid/issues/8), [#9](https://github.com/Desenho-1-2018-G-6/gamid/issues/9) e [#19](https://github.com/Desenho-1-2018-G-6/gamid/issues/19) |- |- |
| RQ2 |  [Observação Participativa](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Observacao-Participativa) | _Must Have_| 3,24 | [0](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Sprint-0) | [#5](https://github.com/Desenho-1-2018-G-6/gamid/issues/5), [#10](https://github.com/Desenho-1-2018-G-6/gamid/issues/10) e [#11](https://github.com/Desenho-1-2018-G-6/gamid/issues/11)| - | - |