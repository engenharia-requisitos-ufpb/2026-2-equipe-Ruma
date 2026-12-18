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
