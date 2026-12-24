# Cadastro de chaves Pix

Projeto de estudo de desenvolvimento back-end, com duração estimada de 15 dias.

## Objetivo

Simular o cadastro e o gerenciamento de chaves Pix de clientes pessoa física em uma instituição financeira fictícia. O projeto deve estudar o Diretório de Identificadores de Contas Transacionais (DICT), do Banco Central do Brasil, e aplicar Java, Spring Boot, MongoDB e Docker em um problema de negócio real.

> **Atenção:** este é um projeto educacional. O DICT utilizado será um simulador HTTP local, baseado no contrato público do Banco Central. Nenhuma chave Pix real será criada, consultada ou excluída. Use apenas dados sintéticos e não utilize credenciais de instituições financeiras.

## O que será desenvolvido

- Cadastro de clientes e contas transacionais fictícias.
- Cadastro de chaves CPF, e-mail, telefone e chave aleatória.
- Listagem e consulta de chaves próprias; exclusão de vínculo.
- Validação de regras de negócio e integração HTTP/XML com o simulador do DICT.
- Persistência e gerenciamento das chaves no MongoDB.
- Testes, documentação OpenAPI e execução local com Docker Compose.

## Arquitetura

Elabore um diagrama da solução no [Draw.io](https://app.diagrams.net/) e explique as escolhas técnicas. Por exemplo, represente os componentes da aplicação, o banco de dados e a integração com o simulador do DICT, indicando como eles se comunicam.

Inclua o link do seu diagrama na descrição do Pull Request de entrega. Consulte as [orientações de arquitetura](docs/04-arquitetura.md).

## Documentação

| Documento | Conteúdo |
| --- | --- |
| [01 — Requisitos funcionais](docs/01-requisitos-funcionais.md) | Escopo, atores e funcionalidades |
| [02 — Regras de negócio](docs/02-regras-de-negocio.md) | Regras oficiais e decisões didáticas |
| [03 — Especificação técnica](docs/03-especificacao-tecnica.md) | Contratos, integração DICT e MongoDB |
| [04 — Arquitetura](docs/04-arquitetura.md) | Orientações para elaborar o diagrama e justificar as escolhas |
| [05 — Critérios de aceite](docs/05-criterios-de-aceite.md) | Cenários para validação da entrega |
| [06 — Plano de desenvolvimento](docs/06-plano-de-desenvolvimento.md) | Backlog de 15 dias e entregáveis |
| [07 — Referências](docs/07-referencias.md) | Links oficiais e materiais para estudar |
| [Contribuição](CONTRIBUTING.md) | Fluxo de branches, commits e revisões |

## Como iniciar

1. Leia a documentação acima, especialmente a API DICT e o manual operacional.
2. Clone o repositório: `git clone https://github.com/wentzpatricia/cadastro-chave-pix.git`.
3. Crie uma branch para iniciar o desenvolvimento.
4. Implemente por etapas e abra solicitações de alteração (Pull Requests) para revisão.

O repositório inicial contém apenas especificações. A estrutura do código, as dependências e as instruções de execução deverão ser construídas pelo desenvolvedor.

## Tecnologias

Java 21, Spring Boot, Maven, Spring Data MongoDB, Docker Compose, OpenAPI/Swagger, JUnit e Mockito. O WireMock é uma opção para simular respostas HTTP; o comportamento com estado pode exigir um pequeno serviço simulado.

A documentação, os nomes de domínio da API própria, os comentários e as mensagens devem estar em português. Identificadores de bibliotecas, palavras reservadas e os campos e valores da API oficial DICT permanecem no idioma original.
