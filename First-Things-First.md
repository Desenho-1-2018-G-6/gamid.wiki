|    Data    | Versão | Modificação | Autor |
|:----------:|:------:|:--:|:---------------:|
| 16/06/2018 | 1.0 | Inicializa o documento com a estrutura básica e completa | Guilherme Augusto, Lucas Malta e André Bedran|

# Sumário

>[1. Introdução](#1-introdução)

>[2. Priorização](#2-priorização)

# First Things First

# 1. Introdução

&emsp;&emsp; A técnica de elicitação FTF (First Things First) trata-se de uma técnica mais elaborada que busca priorizar os requisitos elicitados pela equipe, abordando, de forma prioritária:

* equilibrar os benefícios de cada função contra seus custos;
* definir as implicações que serão acarretadas na arquitetura;
* alinhar requisitos e regras de negócio;
* estabelecer risco técnico e demais dificuldades associadas a um dado requisito;

# 2. Priorização

&emsp;&emsp; No contexto do projeto, com o auxílio da priorização realizada pelo [MoSCoW](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Moscow), foi aplicado esta técnica para nos auxiliar em como iríamos priorizar, mais especificadamente, o desenvolvimento do Framework a partir de um valor de prioridade determinado na tabela construída pelo grupo.

&emsp;&emsp; Primeiramente, houve uma simples reunião de grupo onde definimos que os pesos relativos de cada tópico da tabela seriam dados em relação aos pesos base tratados na instrução de uso da técnica:

| Tipo | Valor |
|:------------:|:-----:|
| Benefício Relativo | 2 |
| Penalidade Relativa | 1 |
| Custo Relativo | 1 |
| Risco Relativo | 0.5 |

&emsp;&emsp; Onde, definido pelo grupo, foi aplicado um valor para cada tipo de indicador definido, onde em um intervalo de 1 a 9, o valor 1 significaria o menor dos valores para cada indicador, tratando o 9 como o maior dos valores.

&emsp;&emsp; Após isso, obtém-se o valor total de cada requisito entre o benefício e a penalidade relativa através da seguinte fórmula:

```
Valor total = (PB * Benefício Relativo) * (PP * Penalidade Relativa)
```

onde,

* PB seria o Peso Relativo do Benefício Relativo e,
* PP seria o Peso Relativo da Penalidade Relativa.

&emsp;&emsp; E, após a definição do Custo Relativo e do Risco Relativo de cada requisito, determina-se a prioridade de cada requisito em relação à todos os valores abordados, obtendo a seguinte fórmula:

```
Prioridade = Valor Total / (PC * Custo Relativo + PR * Risco Relativo)
```
onde,

* PC seria o Peso Relativo do Custo Relativo e,
* PR seria o Peso Relativo da Penalidade Relativa.

&emsp;&emsp; Com isso, obtendo o seguinte resultado:

![Tabela FTF - Resultado](https://user-images.githubusercontent.com/26308278/41500441-94f33912-7167-11e8-9604-b6398364d6bb.png)

[Visualizar melhor](https://user-images.githubusercontent.com/26308278/41500441-94f33912-7167-11e8-9604-b6398364d6bb.png)

&emsp;&emsp; E, realizando a ordenação dos requisitos a partir do valor de suas prioridades, tem-se:

![Tabela FTF - Resultado Ordenado](https://user-images.githubusercontent.com/26308278/41500442-96e14584-7167-11e8-82ea-473af7b846a8.png)

[Visualizar melhor](https://user-images.githubusercontent.com/26308278/41500442-96e14584-7167-11e8-82ea-473af7b846a8.png)

&emsp;&emsp; Para uma melhor análise sobre os requisitos abordados para a criação da tabela First Things Fisrt, é necessário acompanhar a lista de requisitos elicitados, podendo ter acesso entrando no tópico de [Elicitação de Requisitos](https://github.com/Desenho-1-2018-G-6/gamid/wiki/Elicitacao-de-Requisitos).
