# 01 — Requisitos funcionais

## Contexto

O Pix utiliza chaves para localizar os dados de uma conta recebedora. O DICT é o diretório operado pelo Banco Central; a instituição participante mantém seu cadastro de clientes e contas e solicita operações ao diretório. Não confundir DICT com a API Pix de cobranças ou com o SPI, que liquida pagamentos.

O ator do desafio é um operador de testes representando um titular de conta individual fictícia. O identificador da conta serve para delimitar as operações; não representa autenticação real.

## Escopo obrigatório

| ID | Funcionalidade | Resultado esperado |
| --- | --- | --- |
| RF01 | Cadastrar cliente PF | Nome, CPF válido e situação simulada são persistidos. |
| RF02 | Cadastrar conta | Vincular a cliente existente; guardar agência, número, tipo, abertura e situação. |
| RF03 | Solicitar verificação de e-mail/telefone | Criar desafio local de código vinculado à conta e à chave, com validade. |
| RF04 | Cadastrar chave CPF, e-mail, telefone ou aleatória | Verificar titularidade, elegibilidade, consentimento e limite; chamar o DICT simulado e persistir após confirmação. |
| RF05 | Listar chaves | Exibir somente chaves ativas da conta informada. |
| RF06 | Consultar chave própria | Consultar por identificador local; não expor dados de outra conta. |
| RF07 | Excluir chave própria | Solicitar remoção ao simulador; após confirmação, marcar como excluída. |
| RF08 | Integrar com DICT simulado | Enviar e receber XML conforme a operação oficial; tratar erros e indisponibilidade. |
| RF09 | Publicar eventos Kafka | Publicar cadastro ou exclusão confirmados. |
| RF10 | Consumir eventos Kafka | Registrar histórico assíncrono, sem duplicação por identificador do evento. |
| RF11 | Consultar histórico | Retornar eventos da conta, ordenados por data. |
| RF12 | Executar e testar localmente | Documentar a API, testes e execução com Docker Compose. |

## Opcional, apenas após o núcleo funcionar

- Consulta de vínculo no DICT simulado para estudo de uma futura iniciação de pagamento, usando cabeçalhos fictícios exigidos pelo contrato. Não criar uma consulta pública irrestrita por CPF/e-mail/telefone.
- Testes de integração automatizados com Testcontainers.
- Reprocessamento confiável de eventos pendentes (padrão Outbox).

## Fora do escopo

Pagamento Pix, QR Code, cobranças, SPI, pessoa jurídica, contas conjuntas, portabilidade, reivindicação de posse, bloqueio judicial, reconciliação regulatória, integração com Receita Federal, envio real de SMS/e-mail, autenticação completa, antifraude e acesso real à RSFN. Essas exclusões tornam o projeto viável em 15 dias; não significam que sejam dispensáveis num sistema real.
