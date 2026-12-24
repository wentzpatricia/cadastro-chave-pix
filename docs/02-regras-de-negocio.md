# 02 — Regras de negócio

## Regras derivadas do Banco Central

Fontes: [API DICT 2.13.0](https://www.bcb.gov.br/content/estabilidadefinanceira/pix/API-DICT.html), seções Chave e Criar Vínculo; [Manual Operacional do DICT](https://bcb.gov.br/content/estabilidadefinanceira/pix/Regulamento_Pix/X_ManualOperacionaldoDICT.pdf), capítulos 1 e 2; [FAQ Chave Pix](https://bcb.gov.br/meubc/faqs/p/O-que-e-chave-pix) e [Requisitos mínimos de experiência do usuário](https://www.bcb.gov.br/content/estabilidadefinanceira/pix/Regulamento_Pix/IV_RequisitosMinimosparaExperienciadoUsuario.pdf), seção Minhas Chaves.

| ID | Regra |
| --- | --- |
| RN01 | Uma conta PF pode ter até cinco chaves ativas. O limite de vinte para PJ é apenas contexto. |
| RN02 | Um mesmo valor de chave não pode identificar mais de um vínculo ativo, inclusive entre contas do mesmo titular. |
| RN03 | A chave CPF deve ser o CPF da abertura da conta, com onze dígitos sem pontuação. |
| RN04 | E-mail em minúsculas, com até 77 caracteres e formato conforme a especificação DICT. |
| RN05 | Telefone no padrão internacional E.164, começando por + e código de país; até 15 dígitos. |
| RN06 | O DICT gera a chave aleatória (EVP). O cliente não escolhe seu valor. |
| RN07 | A posse do e-mail ou telefone precisa ser verificada previamente por código, em canal autenticado. |
| RN08 | Conta salário (SLRY) não admite cadastro de vínculo. |
| RN09 | Na criação, RequestId é UUID v4 único por participante. Repetição equivalente não cria outro vínculo; reaproveitamento com parâmetros diferentes é inválido (RequestIdAlreadyUsed, HTTP 400 no DICT). |
| RN10 | Dados do titular devem estar conformes ao cadastro da Receita Federal, incluindo nome e situação; situação irregular impede o registro nos casos definidos no manual. |
| RN11 | Deve haver consentimento informado para o registro, incluindo os dados que podem ser exibidos ao pagador e o conhecimento de que telefone/e-mail foram registrados. |

## Adaptações e regras do desafio

| ID | Regra |
| --- | --- |
| RD01 | Aceitar apenas clientes PF fictícios, com dígitos verificadores do CPF válidos e CPF único no cadastro. |
| RD02 | Conta individual ativa do tipo corrente ou poupança; conta salário pode existir localmente para testar rejeição. |
| RD03 | Recuperar CPF, nome e dados bancários do cadastro da conta, nunca confiar nesses campos enviados novamente no pedido de chave. |
| RD04 | Validar situação cadastral simulada (regular/irregular) e nome fictício; não acessar Receita Federal. |
| RD05 | Solicitar consentimento explícito por campo booleano, simulação de uma interface; registrar data. |
| RD06 | Código local de seis dígitos, vinculado à conta/tipo/valor, expirando em cinco minutos e usado uma vez após sucesso. O código fica disponível somente em ambiente de teste; não enviar mensagens reais. Rejeitar código inválido, expirado ou de outra chave. |
| RD07 | Normalizar CPF sem pontuação, e-mail sem espaços externos e em minúsculas, telefone em formato E.164 antes da comparação. Para chave aleatória, omitir valor no pedido. |
| RD08 | Somente a confirmação do simulador torna uma chave ATIVA ou EXCLUIDA. Cadastro negado não cria chave ativa; falha de exclusão conserva o estado anterior. |
| RD09 | Exclusão lógica preserva histórico, libera a vaga na conta e permite novo registro do mesmo valor, com novo RequestId. |
| RD10 | A chave pertence à conta indicada: não consultar ou excluir uma chave de outra conta. |
| RD11 | Validar e reservar o identificador da operação antes da chamada externa; repetir a mesma operação usando o mesmo RequestId, inclusive após timeout. Em resposta incerta, permitir nova tentativa sem presumir que o DICT não processou. |
| RD12 | Preservar o registro das chaves excluídas com a respectiva data de exclusão, sem duplicar os vínculos em novas tentativas da mesma solicitação. |
| RD13 | Não utilizar dados reais, segredos, certificados ou logs com CPF, telefone, e-mail e XML completo. |

A autenticação, a validação oficial da Receita, a assinatura XML e as políticas completas de segurança do Pix são simplificadas. A implementação não deve ser apresentada como compatível com produção.
