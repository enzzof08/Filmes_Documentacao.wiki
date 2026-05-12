# TAP - Projeto Filmes



| Data | Autor | Descrição | Versão|
| -------- | -------- | -------- | ---------- |
| 12/05/2026    | Enzzo Fernandes     | Criação do documento no github  | 1.0 |


## Objetivo
- Desenvolver uma API usando Node.js
- Implementar o uso do CRUD
- Fazer a documentação de endpoints para permitir o uso de terceiros

## Justificativa do Projeto
- Desenvolver um projeto de API sobre filmes, para centralizar suas informações, permitindo as aplicações front-end
- Permitir as mudanças de dados sobre um filme, com base no CRUD 

## Gerente de Projeto
- Enzzo Fernandes (<a target="blank" href="https://github.com/enzzof08">enzzof08</a>)


## Patrocinador
- Yuri Komuta (<a target="blank" href="https://github.com/yurikomuta">yorikomuta</a>) 

## Descrição e principais requisitos
--Requisitos Funcionais:
- RF01 - O sistema deve permitir a criação de um novo registro de filme contendo título, gênero, ano de lançamento e descrição.
- RF02 - O sistema deve retornar uma lista de todos os filmes cadastrados.
- RF03 - O sistema deve permitir a busca de filmes utilizando filtros por
- RF04 - O sistema deve permitir a consulta de um filme específico através de um identificador único (ID).
- RF05 - O sistema deve permitir a edição dos dados de um filme já existente.
- RF06 - O sistema deve permitir a remoção de um filme do catálogo.[

--Requisitos Não funcionais:
- RNF01 - A API deve retornar códigos de status HTTP semânticos (ex: 200, 201 , 400, 404 e 500 ).
- RNF02 - A aplicação deve ser capaz de lidar com múltiplos acessos simultâneos sem perda de integridade de dados.
- RNF03 - O tempo de resposta para qualquer requisição não deve exceder 500ms em condições normais.
- RNF04 - A API deve utilizar exclusivamente o formato JSON para todas as requisições e respostas.

--Requisitos de Negócio