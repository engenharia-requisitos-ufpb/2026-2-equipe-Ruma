# Registro de decisões

Registrar decisões relevantes, inclusive as tomadas em reunião presencial. Recomenda-se 3–5 por marco.

## DEC-001 — Prioridade do lembrete de pagamento/validação
- **Data:** 11/12/2026
- **Problema / necessidade:** Priorizar RF-009 com base na validação.
- **Alternativas consideradas:** Manter Should ou rebaixar para Could
- **Critérios e argumentos:** Menor média (4,21); 1% o escolheria como função única.
- **Decisão e justificativa:** RF-009 passa de Should para Could.
- **Participantes e contribuições:** Toda a equipe (Ana Carolina Camilo, Hugo Ribeiro, João Bosco Duarte, Lara Gomes, Rebeca Belmont e Ruan Campelo). A equipe analisou em conjunto os resultados do questionário e viu que o lembrete era a função menos prioritária para os usuários.
- **Divergências / pendências:** Nenhuma divergência registrada.
- **Impacto:** RF-009, VAL-002
- **Issue / PR:** [PR #2](https://github.com/engenharia-requisitos-ufpb/2026-2-equipe-Ruma/pull/2) (registro da decisão)

## DEC-002 — Ticket visível sem internet
- **Data:** 11/12/2026
- **Problema / necessidade:** 49% dos usuários nem sempre têm internet na entrada.
- **Alternativas consideradas:** Exigir internet para mostrar o ticket na entrada ou permitir que ele seja visto sem conexão
- **Critérios e argumentos:** No questionário, 44% disseram ter internet na entrada só às vezes e 5% raramente.
- **Decisão e justificativa:** Criar RNF-010; se o dispositivo do fiscal também ficar sem sinal, vale a matrícula digitada (RF-013).
- **Participantes e contribuições:** Toda a equipe (Ana Carolina Camilo, Hugo Ribeiro, João Bosco Duarte, Lara Gomes, Rebeca Belmont e Ruan Campelo). A partir do questionário, a equipe concluiu que a falta de internet na fila é um problema real para os estudantes e que o ticket não poderia depender dela.
- **Divergências / pendências:** Nenhuma divergência registrada. Pendência: estabilidade da internet do lado do fiscal (D5).
- **Impacto:** RNF-010, RNF-003, RF-013, UC-002, UC-003
- **Issue / PR:** [PR #2](https://github.com/engenharia-requisitos-ufpb/2026-2-equipe-Ruma/pull/2) (registro da decisão)

## DEC-003 — QR Code e código de validação coexistem
- **Data:** 17/11/2026
- **Problema / necessidade:** Digitar a matrícula na catraca é lento e muitos não a sabem de cor.
- **Alternativas consideradas:** Só QR Code, só código, ou os dois
- **Critérios e argumentos:** Não havia garantia de que os fiscais teriam estrutura para ler o QR Code (D5). Como a entrada já tem onde digitar a matrícula, o mesmo meio pode receber o código. O questionário, aplicado depois, reforçou a decisão: média 4,23 (78% com nota 4 ou 5). Um respondente criticou como "mais um número pra decorar"; por isso o código é exibido no app.
- **Decisão e justificativa:** As duas formas coexistem para o mesmo ticket.
- **Participantes e contribuições:** Toda a equipe (Ana Carolina Camilo, Hugo Ribeiro, João Bosco Duarte, Lara Gomes, Rebeca Belmont e Ruan Campelo). A equipe discutiu se seria possível depender só do QR Code e decidiu em conjunto oferecer também a entrada pelo código.
- **Divergências / pendências:** O ponto discutido foi a falta de certeza sobre o equipamento dos fiscais. Pendência: confirmar com o RU e a SIGAA/TI como a validação será feita (D5).
- **Impacto:** RF-004, RF-005, RNF-002, UC-003
- **Issue / PR:** [PR #2](https://github.com/engenharia-requisitos-ufpb/2026-2-equipe-Ruma/pull/2) (registro da decisão), [PR #1](https://github.com/engenharia-requisitos-ufpb/2026-2-equipe-Ruma/pull/1) (RF-004 e RF-005)

## DEC-004 — Plataformas e meios de pagamento
- **Data:** 15/11/2026
- **Problema / necessidade:** Confirmar plataformas e pagamento.
- **Alternativas consideradas:** Oferecer só parte das formas de pagamento ou todas as que o RU já disponibiliza
- **Critérios e argumentos:** O app deve oferecer as opções que o RU já disponibiliza, para não restringir o usuário. O questionário, aplicado depois, confirmou a escolha: 67% usam Android e 33% iOS; 66% preferem Pix.
- **Decisão e justificativa:** Suportar Android e iOS; pagamento por Pix ou cartão.
- **Participantes e contribuições:** Toda a equipe (Ana Carolina Camilo, Hugo Ribeiro, João Bosco Duarte, Lara Gomes, Rebeca Belmont e Ruan Campelo). A equipe tomou como base as formas de pagamento já aceitas pelo RU.
- **Divergências / pendências:** Nenhuma divergência registrada. Pendência: confirmar se o pagamento pode ser iniciado pelo app (D4).
- **Impacto:** RF-003, RNF-007
- **Issue / PR:** [PR #2](https://github.com/engenharia-requisitos-ufpb/2026-2-equipe-Ruma/pull/2) (registro da decisão)

## DEC-005 — Compra somente no dia do consumo
- **Data:** 16/10/2026
- **Problema / necessidade:** Definir se o app permitiria comprar tickets com antecedência. Os pedidos de compra semanal ou mensal apareceram depois, nas entrevistas (ENT-001) e no questionário (VAL-002).
- **Alternativas consideradas:** Compra antecipada ou agendamento do pagamento
- **Critérios e argumentos:** A regra é institucional e foi identificada na análise documental (ENT-002).
- **Decisão e justificativa:** Manter RN-001; atender em parte com RF-015 e encaminhar à PRAPE/SRU (D1).
- **Participantes e contribuições:** Toda a equipe (Ana Carolina Camilo, Hugo Ribeiro, João Bosco Duarte, Lara Gomes, Rebeca Belmont e Ruan Campelo). Na análise documental, a equipe descobriu que a compra só no dia é uma regra do RU e concluiu que o app deveria respeitá-la.
- **Divergências / pendências:** Nenhuma divergência registrada. Pendência: posição da PRAPE/SRU sobre a compra antecipada (D1).
- **Impacto:** RN-001, RF-015, UC-004
- **Issue / PR:** [PR #2](https://github.com/engenharia-requisitos-ufpb/2026-2-equipe-Ruma/pull/2) (registro da decisão)

## DEC-006 — Fila em tempo real fora desta versão
- **Data:** 11/12/2026
- **Problema / necessidade:** Função bem avaliada (média 4,54; 15% a escolheriam).
- **Alternativas consideradas:** Incluir agora ou avaliar depois
- **Critérios e argumentos:** O RUMA registra só entradas validadas, o que não mede a fila do lado de fora. Apesar da boa avaliação, só 15% a escolheriam como função única, contra 73% da compra pelo celular.
- **Decisão e justificativa:** Não entra nesta versão; dados por faixa de 15 minutos (RF-011) servem de base futura.
- **Participantes e contribuições:** Toda a equipe (Ana Carolina Camilo, Hugo Ribeiro, João Bosco Duarte, Lara Gomes, Rebeca Belmont e Ruan Campelo). A partir do questionário, a equipe concluiu que a fila em tempo real era menos prioritária que a compra do ticket.
- **Divergências / pendências:** Nenhuma divergência registrada. Pendência: reavaliar a função em uma versão futura.
- **Impacto:** RF-011
- **Issue / PR:** [PR #2](https://github.com/engenharia-requisitos-ufpb/2026-2-equipe-Ruma/pull/2) (registro da decisão)

## DEC-007 — Relatórios de uso
- **Data:** 19/11/2026
- **Problema / necessidade:** A administração precisa acompanhar vendas e entradas.
- **Alternativas consideradas:** Manter Won't ou elevar para Should
- **Critérios e argumentos:** Sugestão da professora, discutida pela equipe, que considerou as telas de relatório essenciais para a administração.
- **Decisão e justificativa:** RF-011 passa de Won't para Should e ganha o UC-009.
- **Participantes e contribuições:** Toda a equipe (Ana Carolina Camilo, Hugo Ribeiro, João Bosco Duarte, Lara Gomes, Rebeca Belmont e Ruan Campelo). A partir da sugestão da professora, a equipe discutiu o tema e decidiu em conjunto incluir as telas.
- **Divergências / pendências:** Nenhuma divergência registrada.
- **Impacto:** RF-011, UC-009, UI-011
- **Issue / PR:** [PR #2](https://github.com/engenharia-requisitos-ufpb/2026-2-equipe-Ruma/pull/2) (registro da decisão)

## DEC-008 — Formato do código de validação
- **Data:** 18/12/2026
- **Problema / necessidade:** O protótipo mostra identificadores como RU-0511-0482, mas o código de validação tem 4 caracteres (INC-004).
- **Alternativas consideradas:** Manter o código de 4 caracteres ou adotar o formato RU-0000-0000 como código de validação
- **Critérios e argumentos:** O código de 4 caracteres foi avaliado no questionário (média 4,23; 78% com nota 4 ou 5) e é mais rápido de digitar na entrada. No protótipo, o RU-0000-0000 aparece na cobrança.
- **Decisão e justificativa:** Manter o código de validação com 4 caracteres alfanuméricos. RU-0000-0000 passa a ser o identificador da cobrança.
- **Participantes e contribuições:** Ana Carolina Camilo propôs a decisão para resolver a inconsistência apontada na rastreabilidade; a equipe a aprova na revisão do PR.
- **Divergências / pendências:** Nenhuma divergência registrada até a revisão do PR.
- **Impacto:** RF-004, glossário (01-visao.md), UI-004, UI-011
- **Issue / PR:** [PR #7](https://github.com/engenharia-requisitos-ufpb/2026-2-equipe-Ruma/pull/7)

## DEC-009 — Autenticação do fiscal e do funcionário do RU
- **Data:** 18/12/2026
- **Problema / necessidade:** O login descrito usa matrícula do SIGAA, mas o fiscal é terceirizado e não há requisito para a autenticação dos perfis de fiscal e funcionário (INC-008).
- **Alternativas consideradas:** Credencial individual com perfil atribuído pelo RU, dispositivo do posto já autenticado sem login individual, ou encaminhar a dúvida ao RU e à SIGAA/TI
- **Critérios e argumentos:** O registro de cada entrada precisa identificar o fiscal (RNF-009), o que o login por dispositivo não permite.
- **Decisão e justificativa:** Fiscais e funcionários do RU entram com credencial individual criada pela administração do RU/SRU, com perfil de fiscal ou administrativo.
- **Participantes e contribuições:** Ana Carolina Camilo propôs a decisão para resolver a inconsistência apontada na rastreabilidade; a equipe a aprova na revisão do PR.
- **Divergências / pendências:** Nenhuma divergência registrada até a revisão do PR.
- **Impacto:** RF-001, RF-005, RNF-009, UC-003, UC-006, UC-009
- **Issue / PR:** [PR #7](https://github.com/engenharia-requisitos-ufpb/2026-2-equipe-Ruma/pull/7)

## DEC-010 — Caso de uso para todos os problemas reportados
- **Data:** 18/12/2026
- **Problema / necessidade:** O RF-016 cobre quatro categorias de problema, mas o UC-008 só cobria o reembolso (INC-002).
- **Alternativas consideradas:** Criar um novo caso de uso, ampliar o UC-008 ou reduzir o RF-016 ao reembolso
- **Critérios e argumentos:** As quatro categorias seguem o mesmo fluxo (escolher categoria e ticket, descrever, receber protocolo); só o reembolso muda de destino (PRAPE/SRU).
- **Decisão e justificativa:** O UC-008 passa a se chamar "Reportar problema", com o reembolso como fluxo alternativo A1.
- **Participantes e contribuições:** Ana Carolina Camilo propôs a decisão para resolver a inconsistência apontada na rastreabilidade; a equipe a aprova na revisão do PR.
- **Divergências / pendências:** Nenhuma divergência registrada até a revisão do PR.
- **Impacto:** UC-008, RF-016, 05-casos-de-uso.md
- **Issue / PR:** [PR #7](https://github.com/engenharia-requisitos-ufpb/2026-2-equipe-Ruma/pull/7)

## DEC-011 — Ticket válido para um dia e uma refeição específica
- **Data:** 18/12/2026
- **Problema / necessidade:** O protótipo (`UI-004`) vende ticket por refeição (café da manhã, almoço ou jantar), enquanto `RNF-002` e `UC-002` tratavam um ticket genérico por dia (INC-003).
- **Alternativas consideradas:** Manter um ticket único por dia ou vincular cada ticket a uma data e a uma refeição específica
- **Critérios e argumentos:** O consumo no RU ocorre por turno de refeição; cada ticket corresponde a uma refeição específica do dia, e quem desejar fazer outra refeição (no mesmo dia ou em outro) deve adquirir um novo ticket. Isso alinha o SRS ao protótipo (`UI-004`, `UI-005`, `UI-011`) e aos relatórios por refeição (`RF-011`).
- **Decisão e justificativa:** Cada ticket vale para um dia e uma refeição específica (café da manhã, almoço ou jantar). Consumir outra refeição exige um novo ticket.
- **Participantes e contribuições:** Hugo Ribeiro registrou a definição da equipe para resolver a inconsistência `INC-003`; a equipe revisa na aprovação do PR.
- **Divergências / pendências:** Horários por refeição, expiração e ticket da Categoria I seguem em aberto com o RU e a PRAPE/SRU (D9).
- **Impacto:** 01-visao.md (glossário), RN-001, RF-003, RF-004, RF-006, RF-012, RF-015, RNF-002, UC-002, UC-003, UC-004, 08-rastreabilidade.md
- **Issue / PR:** [PR #8](https://github.com/engenharia-requisitos-ufpb/2026-2-equipe-Ruma/pull/8)

## DEC-012 — Prioridade do registro de auditoria das entradas (RNF-009)
- **Data:** 18/12/2026
- **Problema / necessidade:** `RNF-009` estava classificado como `Could`, mas o relatório de uso (`RF-011`, `Should`) e a validação na entrada (`RF-005`, `Must`) dependem dos registros de entrada (INC-010).
- **Alternativas consideradas:** Manter `RNF-009` como `Could` ou elevar sua prioridade para `Should`
- **Critérios e argumentos:** Um requisito de prioridade `Should` (`RF-011`) não pode depender de um requisito de prioridade menor (`Could`).
- **Decisão e justificativa:** Elevar `RNF-009` de `Could` para `Should`, alinhando sua prioridade ao `RF-011`.
- **Participantes e contribuições:** Hugo Ribeiro registrou a definição da equipe para resolver a inconsistência `INC-010`; a equipe revisa na aprovação do PR.
- **Divergências / pendências:** O prazo de retenção segue dependente da instituição (D7).
- **Impacto:** 03-requisitos.md, RNF-009, 08-rastreabilidade.md
- **Issue / PR:** [PR #8](https://github.com/engenharia-requisitos-ufpb/2026-2-equipe-Ruma/pull/8)

## DEC-013 — Delimitação de visitantes e terceirizados sem SIGAA fora desta versão
- **Data:** 18/12/2026
- **Problema / necessidade:** A `RN-005` prevê acesso de visitantes da Categoria III com autorização prévia da UFPB, mas não havia requisito nem fluxo de acesso para pessoas sem matrícula no SIGAA (`INC-007`, `D2`).
- **Alternativas consideradas:** Criar um novo requisito e fluxo de cadastro/autorização de visitantes sem consulta à PRAPE/SRU e SIGAA/TI, ou delimitar explicitamente o escopo desta versão
- **Critérios e argumentos:** Sem retorno prévio da PRAPE/SRU e da SIGAA/TI para definir o mecanismo de autenticação e autorização de visitantes, propor um fluxo não validado introduziria suposições sem respaldo. Docentes e servidores da Categoria III já possuem credencial institucional no SIGAA.
- **Decisão e justificativa:** Docentes e servidores da Categoria III com login no SIGAA são atendidos normalmente pelo `RF-001`. Visitantes e terceirizados sem credencial no SIGAA ficam fora do escopo desta versão do RUMA, mantendo o fluxo presencial com autorização da PRAPE/SRU (`RN-005`); eventual inclusão futura segue registrada em `D2`.
- **Participantes e contribuições:** Hugo Ribeiro registrou a delimitação de escopo para resolver a inconsistência `INC-007`; a equipe revisa na aprovação do PR.
- **Divergências / pendências:** Eventual atendimento a visitantes/terceirizados sem SIGAA em versões futuras depende de definição institucional (`D2`).
- **Impacto:** 01-visao.md, 02-elicitacao.md (D2), RN-005, RF-001, RF-003, 08-rastreabilidade.md
- **Issue / PR:** [PR #8](https://github.com/engenharia-requisitos-ufpb/2026-2-equipe-Ruma/pull/8)

## DEC-014 — Inclusão dos dados de suporte (RF-016) na política de privacidade (RNF-004)
- **Data:** 18/12/2026
- **Problema / necessidade:** O `RNF-004` listava os dados permitidos para armazenamento no RUMA, mas não mencionava os relatos de problema, protocolos e fotos opcionais enviados voluntariamente no suporte (`RF-016`, `UC-008`).
- **Alternativas consideradas:** Remover o anexo opcional de fotos do `RF-016` ou incluir explicitamente os dados de suporte na lista de dados permitidos do `RNF-004` com limitação de retenção
- **Critérios e argumentos:** O envio de descrição e foto opcional já faz parte do fluxo e do protótipo (`UI-013`) e auxilia a equipe do RU e a PRAPE/SRU na resolução de problemas, desde que não armazene dados bancários/de cartão e respeite prazo de retenção institucional (LGPD).
- **Decisão e justificativa:** Reconciliar `RNF-004` e `RF-016`, incluindo relatos de problema, números de protocolo e anexos fotográficos enviados voluntariamente no suporte na lista de dados permitidos do `RNF-004`, mantidos apenas pelo prazo necessário ao atendimento e sem dados bancários ou de cartão.
- **Participantes e contribuições:** Hugo Ribeiro registrou o ajuste de consistência; a equipe revisa na aprovação do PR.
- **Divergências / pendências:** O prazo exato de retenção dos relatos e anexos depende de validação institucional (`VAL-004`).
- **Impacto:** 03-requisitos.md, RNF-004, RF-016, UC-008, 08-rastreabilidade.md
- **Issue / PR:** [PR #8](https://github.com/engenharia-requisitos-ufpb/2026-2-equipe-Ruma/pull/8)
