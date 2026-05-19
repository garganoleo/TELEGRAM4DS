# TELEGRAM4DS
## Dicionário de Dados

Este documento descreve a estrutura dos campos que compõem o TELEGRAM4DS um conjunto de dados rotulado manualmente com 2.000 perguntas coletadas em 10 grupos públicos do Telegram focados em Ciência de Dados e Inteligência Artificial no Brasil

## Visão geral

Cada registro do dataset representa uma **mensagem** enviada por um usuário dentro de um grupo, com seu respectivo conteúdo textual, data de envio e categoria atribuída manualmente.

## Estrutura dos campos

| Nome do Campo | Formato  | Descrição                            |
|---------------|----------|--------------------------------------|
| Id_Grupo      | String   | Identificador único do Grupo         |
| Id_Mensagem   | String   | Identificador único da Mensagem      |
| Data          | Datetime | Data no formato ISO 8601             |
| Id_Usuario    | String   | Identificador único do Usuário       |
| Texto         | String   | Texto da Mensagem                    |
| Categoria     | String   | Categoria definida manualmente       |

## Detalhamento dos campos

### Id_Grupo
- **Formato:** String
- **Descrição:** Identificador único do grupo no qual a mensagem foi publicada.


### Id_Mensagem
- **Formato:** String
- **Descrição:** Identificador único de cada mensagem.


### Data
- **Formato:** Datetime (padrão **ISO 8601**, ex.: `2024-05-18T14:32:00Z`)
- **Descrição:** Data e hora em que a mensagem foi enviada.


### Id_Usuario
- **Formato:** String
- **Descrição:** Identificador único do usuário que enviou a mensagem.


### Texto
- **Formato:** String
- **Descrição:** Conteúdo textual da mensagem.


### Categoria
- **Formato:** String
- **Descrição:** Categoria atribuída manualmente à mensagem.



