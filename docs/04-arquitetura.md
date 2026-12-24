# 04 — Arquitetura e escolhas técnicas

## Objetivo

Projetar a arquitetura da solução e justificar como as tecnologias escolhidas atendem aos requisitos. O desenho deverá ser elaborado durante o desenvolvimento, não sendo fornecido um diagrama pronto.

## O que representar

O diagrama deve mostrar, no mínimo:

- A origem das requisições da API.
- A aplicação Java com Spring Boot e a organização de suas responsabilidades.
- A persistência no MongoDB.
- A comunicação HTTP/XML entre a aplicação e o DICT simulado.
- O ambiente local executado com Docker Compose.
- O sentido e o protocolo das comunicações entre os componentes.

Como exemplo de representação, um cliente de testes pode enviar uma requisição HTTP/JSON para a aplicação. No desenho, identifique a relação entre esses componentes com uma seta e o protocolo utilizado. Repita essa lógica para os demais componentes de acordo com a solução implementada.

## Justificativas técnicas

Explique as decisões adotadas, como:

- Organização das camadas e separação de responsabilidades.
- Estratégia para comunicação com o simulador e tratamento de erros.
- Modelagem e persistência dos dados no MongoDB.
- Configuração e isolamento do ambiente local.
- Estratégia para evitar duplicidade no cadastro e recuperar operações com resultado incerto.

Uma aplicação organizada em camadas é uma opção para o projeto, mas a organização efetiva deve ser justificada conforme a implementação. Não é necessário utilizar microsserviços ou infraestrutura adicional.

## Entrega

Crie o diagrama no [Draw.io](https://app.diagrams.net/) e disponibilize um link com permissão de visualização. Inclua esse link na descrição do Pull Request de entrega final e explique as decisões técnicas tomadas. Opcionalmente, versione também o arquivo editável no repositório.

## Limitações

Esta é uma simulação local, sem acesso ao sistema financeiro real. A integração externa e a persistência não compartilham uma transação; documente como a solução trata falhas e quais limitações permanecem.
