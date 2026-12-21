# 06 — Plano de desenvolvimento (15 dias)

O prazo é estimado para um desafio júnior. Priorize cadastro e integração antes das evoluções opcionais. Se houver bloqueio, informe o que foi estudado e o que falta, em vez de entregar código não compreendido.

| Dias | Tarefa | Entrega |
| --- | --- | --- |
| 1–2 | Ler DICT e manual; registrar dúvidas; configurar Java, Maven e Spring Boot | Projeto inicial com decisão de versões |
| 3 | Configurar Compose e MongoDB | Ambiente local e teste de conexão |
| 4–5 | Cadastro de cliente e conta | Endpoints, DTOs e testes |
| 6–7 | Regras e verificação fictícia | Validações de chave, consentimento e limite |
| 8–9 | Implementar simulador e cliente HTTP/XML | Testes de sucesso, duplicidade e timeout |
| 10 | Cadastro idempotente, listagem e exclusão | Fluxo completo de chaves |
| 11–12 | Kafka produtor e consumidor | Histórico e deduplicação |
| 13–14 | Testes, falhas, revisão | Critérios de aceite e correções |
| 15 | Documentação de execução e demonstração | PR final para revisão |

## Sugestões de tarefas no GitHub

- [ ] Configurar projeto e ambiente local (RF12).
- [ ] Implementar clientes e contas (RF01–02).
- [ ] Implementar regras de negócio e verificação (RF03).
- [ ] Implementar integração com DICT simulado e cadastro (RF04, RF08).
- [ ] Implementar consultas próprias e exclusão (RF05–07).
- [ ] Implementar publicação, consumo e histórico (RF09–11).
- [ ] Testar e documentar (RF12, critérios CT01–CT28).

## Entregáveis

Código-fonte, configuração Docker Compose, simulador, testes, documentação de execução e evidências de validação. O desenvolvedor deverá conseguir explicar as escolhas, demonstrar uma chave criada e excluída, localizar os dados no MongoDB e explicar por que Kafka é assíncrono.
