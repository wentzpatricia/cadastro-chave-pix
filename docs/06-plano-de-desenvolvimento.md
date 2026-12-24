# 06 — Plano de desenvolvimento (15 dias)

O prazo é estimado. Priorize cadastro e integração antes das evoluções opcionais.

| Dias | Tarefa | Entrega |
| --- | --- | --- |
| 1–2 | Ler DICT e manual; planejar a arquitetura; configurar Java, Maven e Spring Boot | Projeto inicial e esboço da arquitetura |
| 3 | Configurar Compose e MongoDB | Ambiente local e teste de conexão |
| 4–5 | Cadastro de cliente e conta | Endpoints, DTOs e testes |
| 6–7 | Regras e verificação fictícia | Validações de chave, consentimento e limite |
| 8–9 | Implementar simulador e cliente HTTP/XML | Testes de sucesso, duplicidade e timeout |
| 10 | Cadastro idempotente, listagem e exclusão | Fluxo completo de chaves |
| 11–12 | Tratamento de erros e idempotência | Cenários de falha e recuperação |
| 13–14 | Testes, falhas, revisão | Critérios de aceite e correções |
| 15 | Documentação de execução, diagrama e demonstração | PR final com link do Draw.io |

## Sugestões de tarefas no GitHub

- [ ] Configurar projeto e ambiente local (RF09).
- [ ] Implementar clientes e contas (RF01–02).
- [ ] Implementar regras de negócio e verificação (RF03).
- [ ] Implementar integração com DICT simulado e cadastro (RF04, RF08).
- [ ] Implementar consultas próprias e exclusão (RF05–07).
- [ ] Elaborar o diagrama de arquitetura e justificar as escolhas (RF10).
- [ ] Testar e documentar (RF09, critérios CT01–CT26).

## Entregáveis

Código-fonte, configuração Docker Compose, simulador, testes, documentação de execução, evidências de validação e link do diagrama Draw.io na descrição do PR final. O desenvolvedor deverá conseguir explicar as escolhas, demonstrar uma chave criada e excluída e localizar os dados no MongoDB.
