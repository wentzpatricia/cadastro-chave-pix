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
| CT20 | Mock retorna 503 | 503; não criar chave ativa nem evento de sucesso |
| CT21 | Mock demora além do timeout | 504; permitir retomar com mesmo identificador; não assumir ausência externa |
| CT22 | Mesma solicitação e mesmos parâmetros | Mesmo resultado sem duplicar vínculo ou histórico |
| CT23 | Mesmo identificador, parâmetros diferentes | 409 |
| CT24 | Cadastro e exclusão bem-sucedidos | Um evento lógico por operação |
| CT25 | Consumir o mesmo evento duas vezes | Apenas um registro no histórico |
| CT26 | Kafka indisponível após confirmação | Estado local preservado; falha registrada e procedimento de recuperação documentado |
| CT27 | Exclusão externa falha | Chave permanece ativa localmente |
| CT28 | Subir ambiente com Compose e executar cenário de ponta a ponta | Evidência de API, MongoDB, mock e Kafka funcionando |

## Definição de pronto

- Requisitos obrigatórios demonstrados; pendências explicitadas.
- Testes unitários de validação e serviços, mais evidências dos cenários integrados.
- Nenhum dado real ou segredo versionado.
- Documentação de execução reproduzível e link para Swagger.
- Solicitação de alteração revisada; alterações justificadas.
