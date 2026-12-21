# 03 — Especificação técnica

## 1. API própria (JSON)

Os caminhos abaixo são propostas do desafio, não são endpoints do Banco Central. Use nomes de domínio em português.

| Método | Caminho | Sucesso |
| --- | --- | --- |
| POST | /api/v1/clientes | 201 |
| GET | /api/v1/clientes/{id} | 200 |
| POST | /api/v1/contas | 201 |
| GET | /api/v1/contas/{id} | 200 |
| POST | /api/v1/contas/{id}/verificacoes | 201 |
| POST | /api/v1/contas/{id}/chaves-pix | 201 |
| GET | /api/v1/contas/{id}/chaves-pix | 200 |
| GET | /api/v1/contas/{id}/chaves-pix/{idChave} | 200 |
| DELETE | /api/v1/contas/{id}/chaves-pix/{idChave} | 204 |
| GET | /api/v1/contas/{id}/eventos-chaves | 200 |

### Exemplo de cadastro

Cabeçalho `Idempotency-Key`: UUID v4, gerado uma vez pelo cliente para a operação. O serviço usa o mesmo valor como RequestId do DICT.

```json
{
  "tipo": "EMAIL",
  "valor": "cliente@example.invalid",
  "idVerificacao": "verificacao-ficticia",
  "codigoVerificacao": "123456",
  "consentimento": true
}
```

Resposta HTTP 201:

```json
{
  "id": "chave-ficticia",
  "idConta": "conta-ficticia",
  "tipo": "EMAIL",
  "valor": "cliente@example.invalid",
  "situacao": "ATIVA",
  "dataCriacao": "2026-12-01T12:00:00Z"
}
```

Tipos próprios: `CPF`, `EMAIL`, `TELEFONE`, `ALEATORIA`; mapear para `CPF`, `EMAIL`, `PHONE`, `EVP`. Para CPF dispensar desafio de código; para ALEATORIA omitir valor e código. Para verificação, informar tipo e valor; devolver identificador e expiração (código acessível somente em testes). Para cliente, nome/CPF/situação cadastral simulada; para conta, idCliente/agência/número/tipo/dataAbertura/situação. O ISPB fictício é configuração.

### Erros da API própria

| HTTP | Cenário |
| --- | --- |
| 400 | Dados inválidos, código inválido, consentimento ausente ou conta inelegível |
| 404 | Conta, cliente ou chave própria inexistente |
| 409 | Chave já vinculada, quinta vaga já ocupada (tentativa da sexta) ou identificador reutilizado com dados diferentes |
| 502 | Resposta externa inválida ou inesperada |
| 503 | Dependência externa indisponível |
| 504 | Tempo de espera excedido |

Padronizar o JSON de erros com código, mensagem em português e identificador de correlação; não devolver o XML ou dados sensíveis. A API própria pode mapear o HTTP 400 RequestIdAlreadyUsed do DICT para 409; não alterar o contrato do simulador.

## 2. API oficial DICT

**Fonte de verdade:** [especificação oficial 2.13.0](https://www.bcb.gov.br/content/estabilidadefinanceira/pix/API-DICT.html), consultada em 21/12/2026. Use o botão de download da especificação OpenAPI nessa página para consultar os esquemas completos.

| Operação | Caminho oficial (relativo à base /api/v2) | Uso no desafio |
| --- | --- | --- |
| Criar vínculo | POST /entries | Obrigatório |
| Remover vínculo | POST /entries/{Key}/delete | Obrigatório; não é DELETE |
| Consultar vínculo | GET /entries/{Key} | Opcional, simulação de iniciação de pagamento |
| Atualizar vínculo | PUT /entries/{Key} | Fora do escopo |
| Reivindicações/portabilidade | POST /claims | Fora do escopo |

A documentação também descreve verificação de existência POST /keys/check sob /api-np/v2, reconciliação, notificações e estatísticas. Não são necessárias neste MVP.

O serviço oficial exige rede e credenciais de participante, mTLS e assinatura digital nas escritas; as respostas são assinadas e precisam ser verificadas. O [QuickStart oficial](https://github.com/bacen/pix-dict-quickstart) explica o acesso restrito. Não há sandbox público anônimo identificado. Não tentar atingir os endereços reais: configurar exclusivamente a URL do simulador na rede Docker, por exemplo `http://dict-simulado:8080/api/v2`.

### Cadastro: contrato XML

Gerar CreateEntryRequest com Entry (Key, KeyType, Account, Owner), Reason=USER_REQUESTED e RequestId. Account inclui Participant, Branch quando aplicável, AccountNumber, AccountType (ex. CACC), OpeningDate; Owner inclui Type=NATURAL_PERSON, TaxIdNumber e Name. Omitir Key na solicitação EVP; obter a chave retornada em Entry.Key. Usar application/xml e consultar exemplos oficiais, inclusive formato e opcionalidade dos campos. Apenas no mock pode-se ignorar assinatura.

Verificar HTTP 201 e CreateEntryResponse: retornar valor confirmado, data de criação e CorrelationId. Tratar 400, 403, 409, 503 e falhas de conexão; o simulador deve diferenciar conflito de vínculo e RequestIdAlreadyUsed (400).

### Remoção: contrato XML

DeleteEntryRequest deve conter Key (igual ao caminho, codificado corretamente na URL), Participant e Reason=USER_REQUESTED. O retorno de sucesso é HTTP 200 e DeleteEntryResponse. Tratar 400, 403, 404 e 503. Nunca remover fisicamente o vínculo local antes de confirmar a remoção externa.

### Consulta opcional

O GET oficial exige PI-RequestingParticipant, PI-PayerId e PI-EndToEndId. Use valores fictícios coerentes e estude a finalidade de limitação de requisições. A listagem de chaves próprias utiliza MongoDB, não uma sequência de consultas ao DICT.

### Simulação local

O serviço simulado é separado da aplicação. Deve manter o conjunto de vínculos fictícios ativos, gerar EVP por UUID, reproduzir duplicidade e repetir o resultado de um RequestId equivalente. Deve permitir cadastrar, excluir e cadastrar novamente; testar indisponibilidade e timeout. WireMock é útil para respostas e cenários de erro; se respostas estáticas não suportarem estado dinâmico, escolha um pequeno simulador Java ou extensão do WireMock. Não é necessário reproduzir todo o DICT. Documentar como carregar dados e forçar falhas em testes. Configurar timeout finito; não fazer tentativas infinitas.

## 3. MongoDB

| Coleção | Campos principais |
| --- | --- |
| clientes | id, nome, cpf, situacaoCadastral, dataCriacao |
| contas | id, idCliente, agencia, numero, tipo, situacao, dataAbertura |
| chaves_pix | id, idConta, tipo, valor, situacao, idSolicitacao, dataCriacao, dataExclusao, dataConsentimento |
| verificacoes | id, idConta, tipo, valor, codigo (preferencialmente hash), expiraEm, utilizada |
| solicitacoes_cadastro | idSolicitacao, resumoDosParametros, situacao, idChave, dados necessários para retomar |
| eventos_chaves | idEvento, idChave, idConta, tipoEvento, tipoChave, dataOcorrencia |

CPF e identificador da solicitação: índices únicos; chaves: unicidade de valor ATIVO (índice parcial); histórico: unicidade de idEvento. Indexar conta/situação. Para concorrência nas cinco vagas, documentar e testar serialização ou reserva atômica por conta; se não for possível no prazo, declarar a limitação (execução de estudo sem concorrência). Não armazenar CPF como número.

## 4. Kafka

Tópico `eventos-chaves-pix`, chave de partição idConta, grupo consumidor `auditoria-chaves-pix`. Publicar eventos somente após escrita confirmada. O consumidor grava o histórico de modo idempotente por idEvento. Exemplo:

```json
{
  "idEvento": "evento-ficticio",
  "tipoEvento": "CHAVE_CADASTRADA",
  "idChave": "chave-ficticia",
  "idConta": "conta-ficticia",
  "tipoChave": "EMAIL",
  "dataOcorrencia": "2026-12-01T12:00:00Z"
}
```

A exclusão gera CHAVE_EXCLUIDA. Não publicar valor da chave, CPF ou nome. Considerar entrega pelo menos uma vez; confirmar processamento após escrita, tratar falha do consumidor e não duplicar auditoria.

MongoDB e Kafka não compartilham uma transação: falha na publicação após persistência não deve desfazer um vínculo confirmado nem apresentar falso erro de cadastro. Registrar falha de publicação sem dados sensíveis e documentar recuperação manual/reenvio com idEvento estável; Outbox é evolução opcional. Falha local após sucesso externo também exige retomar com o mesmo RequestId, sem presumir inexistência.

## 5. Requisitos não funcionais

- Java 21, versão estável do Spring Boot compatível e Maven; anotar versões escolhidas.
- Spring Web, Validation, Spring Data MongoDB, Spring Kafka; OpenAPI/Swagger e testes JUnit/Mockito.
- Organização em camadas, DTOs, serviços, repositórios, cliente HTTP e tratamento centralizado de exceções.
- Docker Compose com aplicação, MongoDB, Kafka (modo KRaft, se compatível) e simulador; rede isolada, portas de administração restritas ao ambiente local, volumes e configuração por ambiente.
- Documentar comando para iniciar, testar, popular dados fictícios e limpar ambiente local. Não publicar credenciais.
- Testes unitários de regras; evidência de integração HTTP, persistência e consumo de eventos.
