# 05 — Critérios de aceite

Use cenários reproduzíveis com dados sintéticos. Os códigos da tabela são os da API própria.

| ID | Cenário | Resultado |
| --- | --- | --- |
| CT01 | Cliente com CPF válido e conta ativa | Cliente e conta persistidos |
| CT02 | Cliente com CPF inválido ou duplicado | 400 ou 409 conforme o caso |
| CT03 | Chave CPF igual ao CPF do titular | 201 com chave ATIVA |
| CT04 | CPF diferente do titular | 400 e nenhuma chamada de criação ao DICT |
| CT05 | E-mail válido, código correto, consentimento | 201; valor normalizado |
| CT06 | E-mail inválido, código errado/expirado/de outra chave | 400 |
| CT07 | Telefone E.164 válido e verificado | 201 |
| CT08 | Telefone fora do padrão | 400 |
| CT09 | Chave aleatória sem valor | 201; valor gerado pelo mock |
| CT10 | Quinta chave em conta PF | 201 |
| CT11 | Sexta chave em conta PF | 409 |
| CT12 | Mesmo valor ativo em outra conta | 409 |
| CT13 | Conta inativa, salário ou situação cadastral irregular | 400 |
| CT14 | Sem consentimento | 400 |
| CT15 | Listar chaves | Apenas as ativas da conta |
| CT16 | Consultar chave de outra conta | 404 |
| CT17 | Excluir chave ativa | 204; situação EXCLUIDA e vaga liberada |
| CT18 | Excluir chave inexistente ou de outra conta | 404 |
| CT19 | Cadastrar novamente valor excluído com nova solicitação | 201 |
| CT20 | Mock retorna 503 | 503; não criar chave ativa |
| CT21 | Mock demora além do timeout | 504; permitir retomar com mesmo identificador; não assumir ausência externa |
| CT22 | Mesma solicitação e mesmos parâmetros | Mesmo resultado sem duplicar vínculo |
| CT23 | Mesmo identificador, parâmetros diferentes | 409 |
| CT24 | Exclusão externa falha | Chave permanece ativa localmente |
| CT25 | Subir ambiente com Compose e executar cenário de ponta a ponta | Evidência de API, MongoDB e mock funcionando |
| CT26 | Apresentar diagrama de arquitetura | Link acessível no PR final, componentes, comunicação e justificativas documentados |

## Definição de pronto

- Requisitos obrigatórios demonstrados; pendências explicitadas.
- Testes unitários de validação e serviços, mais evidências dos cenários integrados.
- Nenhum dado real ou segredo versionado.
- Documentação de execução reproduzível e link para Swagger.
- Link do diagrama na solicitação de alteração final; decisões técnicas justificadas.
