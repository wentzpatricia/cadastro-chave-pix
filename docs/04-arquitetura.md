# 04 — Arquitetura e escolhas técnicas

![Diagrama de arquitetura](diagramas/arquitetura.svg)

[Editar diagrama no Draw.io](diagramas/arquitetura.drawio)

## Componentes e responsabilidades

| Componente | Escolha | Por quê |
| --- | --- | --- |
| API de gerenciamento | Java 21 e Spring Boot | Praticar orientação a objetos, injeção de dependências, REST, validação e exceções. |
| Persistência | Spring Data MongoDB | Aprender documentos, consultas e índices. Os relacionamentos são representados por identificadores; não é exigência do DICT. |
| Integração externa | Cliente HTTP/XML | Isolar o contrato do Bacen da API JSON própria; converter DTOs e tratar falhas. |
| Simulador DICT | Serviço HTTP local com estado; WireMock para cenários | Reproduzir contrato e falhas sem credenciais do sistema financeiro. |
| Mensageria | Apache Kafka e Spring Kafka | Desacoplar a auditoria do cadastro. Praticar produtor, tópico, grupo, offset e consumo idempotente. |
| Ambiente | Docker e Docker Compose | Reproduzir o ambiente sem instalação manual de todos os serviços. |
| Testes | JUnit, Mockito e Swagger | Validar regras e demonstrar API ao revisor, sem precisar de front-end. |

## Por que um monólito em camadas?

A aplicação principal é um único projeto Spring Boot, com módulos/pacotes para controladores, serviços, modelos, DTOs, repositórios, integração, mensageria e exceções. O simulador representa uma dependência externa, e não uma segunda aplicação de negócio. Evitamos microsserviços, Kubernetes e abstrações excessivas porque o objetivo é aprender os fundamentos em 15 dias.

## Fluxo de cadastro

![Fluxo de cadastro de chave](diagramas/fluxo-cadastro.svg)

[Editar fluxo no Draw.io](diagramas/fluxo-cadastro.drawio)

O cadastro é síncrono até o DICT e a persistência local. A auditoria é assíncrona: o serviço publica um evento e o consumidor o grava depois. Kafka não é responsável por decidir se a chave foi criada. A resposta de cadastro não espera a leitura do evento pelo consumidor.

Para editar qualquer desenho, baixe o arquivo .drawio e use [app.diagrams.net](https://app.diagrams.net/), Arquivo → Abrir de → Dispositivo. Após alteração, exporte o SVG correspondente para manter a prévia do GitHub sincronizada.

## Limitações conhecidas

Projeto acadêmico, sem compliance bancário integral. As falhas entre DICT, MongoDB e Kafka não são atomicamente resolvidas. O desenvolvedor deve explicar as estratégias e limitações de recuperação; evolução: Outbox, reconciliação, autenticação e controle de concorrência distribuído.
