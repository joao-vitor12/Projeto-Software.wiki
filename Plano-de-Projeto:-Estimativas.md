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

* imensão Organizacional (0-6) = 5

* Dimensão de infraestrutura de desenvolvimento (0-6) = 3

* Dimensão da equipe (0-6) = 4

*  Dimensão da tecnologia (0-6) = 5

*  Dimensão de processo (0-6) = 3

*  Dimensão de negócio (0-6) = 4

