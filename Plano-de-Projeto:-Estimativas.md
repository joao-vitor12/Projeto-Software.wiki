1. Estime os PNAs, analisando para cada caso de uso: tipo de interação, regras de negócio, entidades e tipo de manipulação.

📒UC ‐ 01 | Cadastrar Time
| Descrição           | Número |
|---------------------|--------|
| Tipo de Integração: humano + sistema | 5   |
| Regras de Negócio: Uma regra de negocio - O time tem que possuir registro na FIFA para a realização do cadastro | 1      |
| Entidades: Time Contratante / Time Ofertado      | 2      |
| Tipo de Manipulação: Criar | 2      |
| Total               |   10  |

📒UC ‐ 02 | Colocar Jogador a venda
| Descrição           | Número |
|---------------------|--------|
| Tipo de Integração: humano  | 3      |
| Regras de Negócio: Uma regra de negocio - O time ofertado precisa ter cadastro no aplicativo  | 1      |
| Entidades: Time Ofertado      | 1      |
| Tipo de Manipulação: Criar | 2      |
| Total               |  7   |

📒UC ‐ 03 | Analisar Jogador
| Descrição           | Número |
|---------------------|--------|
| Tipo de Integração: humano+ sistema | 3      |
| Regras de Negócio: Uma regra de negocio - O time ofertado precisa ter cadastro no aplicativo  | 1      |
| Entidades: Time Contratante      | 1      |
| Tipo de Manipulação: Leitura | 1      |
| Total               |   6  |

📒UC ‐ 04 | Enviar Proposta
| Descrição           | Número |
|---------------------|--------|
| Tipo de Integração: humano  | 3      |
| Regras de Negócio: Duas regra de negocio - O time contratante deve fazer proposta apenas aos jogadores à venda e precisa ter cadastro no aplicativo  | 2      |
| Entidades: Time Contratante      | 1      |
| Tipo de Manipulação: Criar  | 2      |
| Total               |   8  |


📒UC ‐ 05 | Receber Proposta
| Descrição           | Número |
|---------------------|--------|
| Tipo de Integração: humano | 3      |
| Regras de Negócio: Duas regra de negocio - O time ofertado deve ter cadastro no aplicativo e o seu jogador precisa estar posto a venda  | 2      |
| Entidades: Time Ofertado     | 1      |
| Tipo de Manipulação: Atualizar  | 3      |
| Total               |   9  |

2. Calcule o valor dos PUCs usando o valor do DA=23

* Cálculo do PNA = 10 + 7 + 6 + 8 + 9 = 40

* Cálculo do PA = 40 * 1 = 40

* Cálculo do PUC = (40 * 23)/36 = 25,6

3. Calcule o esforço, prazo e custo do projeto levando em consideração: tamanho da equipe, valor hora de trabalho = $70,00, jornada de trabalho de 8 horas e uma estimativa de 20horas por PUC.

* Cálculo do esforço = 20 * 25,6 = 512 horas

* Cálculo do prazo = (512/3)/8 = 21,3 dias

* Cálculo do custo = 512 * 70 = $35.840




