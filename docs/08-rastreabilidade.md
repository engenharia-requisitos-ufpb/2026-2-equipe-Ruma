# 8. Rastreabilidade e consistência

| Necessidade / origem | Requisito | Regra | Caso de uso | Protótipo | Validação | Situação |
|---|---|---|---|---|---|---|
| Usuário / Marco I, Portaria (ENT-002) | RF-001 | — | UC-001 | UI-001 | VAL-001 | A verificar |
| Sistema / Portaria UFPB nº 278/2025 (ENT-002) | RF-002 | RN-002 | UC-001 | UI-002 | — | A verificar |
| Usuário / Entrevistas (ENT-001) | RF-003 | RN-001, RN-003 | UC-002 | UI-003 | VAL-001, VAL-002 | A verificar |
| Sistema / Marco I | RF-004 | RN-001 | UC-002 | UI-005 | VAL-002 | A verificar |
| Fiscal / Marco I | RF-005 | — | UC-003 | UI-009 | VAL-002 | A verificar |
| Sistema / Brainstorming (ENT-003) | RF-006 | RN-001 | UC-003 | UI-009 | — | A verificar |
| Usuário / Marco I | RF-007 | — | UC-005 | UI-006 | VAL-002 | A verificar |
| Sistema / Marco I | RF-008 | — | UC-005, UC-006 | UI-006 | VAL-002 | A verificar |
| Sistema / Funcionária do RU (ENT-001) | RF-009 | — | UC-002, UC-003, UC-004 | — | VAL-002 | A verificar |
| Funcionário / Marco I | RF-010 | — | UC-005, UC-006 | UI-010 | — | A verificar |
| Funcionário / Marco I | RF-011 | — | UC-009 | UI-011 | VAL-001, VAL-002 | A verificar |
| Sistema / Equipe (a confirmar com PRAPE/SRU) | RF-012 | RN-002 | UC-002 | UI-002 | VAL-002 | A verificar |
| Fiscal / Marco I | RF-013 | — | UC-003 | UI-009 | — | A verificar |
| Usuário / Equipe | RF-014 | RN-004 | UC-007 | UI-007 | — | A verificar |
| Usuário / Entrevistas (ENT-001) | RF-015 | RN-001, RN-003 | UC-004 | UI-004 | VAL-002 | A verificar |
| Usuário / Equipe | RF-016 | RN-006 | UC-008 | UI-008, UI-013 | — | A verificar |
| Usuário / Equipe | RF-017 | — | — | UI-012 | — | A verificar |
| Fiscal / Marco I (RF-005), proposta da equipe (valor a confirmar com o RU) | RNF-001 | — | UC-003 | — | VAL-001 | A verificar |
| Regra do RU (RN-001) | RNF-002 | RN-001 | UC-002, UC-003 | — | — | A verificar |
| Fiscal / Marco I (RF-013), questionário (VAL-002) | RNF-003 | — | UC-003 | — | VAL-001, VAL-002 | A verificar |
| LGPD, Portaria e Marco I | RNF-004 | RN-003 | UC-001, UC-002, UC-004, UC-007, UC-009 | — | — | A verificar |
| Sistema / Equipe (meta a confirmar com o RU) | RNF-005 | — | UC-002, UC-003 | — | — | A verificar |
| Usuário / Equipe (diretriz de interface, valor a confirmar com o RU) | RNF-006 | — | UC-002 | — | — | A verificar |
| VAL-002 (67% Android, 33% iOS) | RNF-007 | — | UC-001, UC-005 | — | VAL-002 | A verificar |
| Usuário / Equipe (diretriz de interface), WCAG 2.1, nível AA | RNF-008 | — | UC-001, UC-005 | — | — | A verificar |
| Fiscal / Marco I (RF-005), Funcionário do RU / Marco I (RF-011) | RNF-009 | — | UC-003, UC-009 | — | — | A verificar |
| VAL-002 (49% nem sempre têm internet na entrada) | RNF-010 | — | UC-002, UC-003 | — | VAL-002 | A verificar |

## Inspeção de consistência
- [x] Todo requisito tem origem ou justificativa documentada
- [x] Todo RF importante está coberto por caso de uso ou justificativa
- [ ] Protótipos não introduzem funções sem requisito ou decisão
- [ ] Regras de negócio aparecem nos fluxos relevantes
- [ ] Alterações aprovadas foram propagadas aos artefatos afetados
- [x] Relações foram conferidas, não apenas copiadas

## Problemas encontrados
A gravidade é uma estimativa a confirmar pela equipe.

| ID | Artefatos em conflito | Problema | Gravidade | Issue | Situação |
|---|---|---|---|---|---|
| INC-001 | RF-017, UC | RF-017 não tem caso de uso nem aparece na matriz casos de uso x requisitos. | G2 | — | Justificado em RF-017: consulta simples, coberta pelo CA-01 |
| INC-002 | RF-016, UC-008 | RF-016 cobre quatro categorias de problema, UC-008 só cobre reembolso. | G2 | — | Resolvido (DEC-010): UC-008 ampliado para "Reportar problema" |
| INC-003 | RNF-002, UC-002, UI-004 | O protótipo vende ticket por refeição (café, almoço, jantar), RNF-002 e UC-002 tratam um ticket por dia. | G3 | — | Aberto |
| INC-004 | RF-004, UI-004, UI-011 | O protótipo mostra identificadores como RU-0511-0482 (cobrança) e RU-0711-2290 (coluna "código" do relatório), o código de validação tem 4 caracteres. | G2 | — | Resolvido (DEC-008): RU-0000-0000 identifica a cobrança; a coluna "código" da UI-011 ainda precisa ser renomeada no protótipo |
| INC-005 | UI-003, 006, 007, 008, 010 | Compra imediata, cardápio, edição, dependentes e reembolso não têm tela no protótipo. | G2 | — | Aberto |
| INC-006 | UI-011 | Tela de exportação mostra 186 códigos recusados, o relatório mostra 135. | G1 | — | Resolvido: tela 15 do protótipo corrigida para 135 |
| INC-007 | RN-005, UC-001 | Visitantes (Categoria III) não têm requisito nem fluxo de acesso (D2). | G3 | — | Aberto |
| INC-008 | RF-001, UC-003, UC-006, UC-009 | Não há requisito para autenticação e perfis de fiscal e funcionário, o login descrito usa matrícula. | G3 | — | Resolvido (DEC-009): credencial individual com perfil atribuído pela administração do RU/SRU |
| INC-009 | RNF-008 | Área de toque é critério de nível AAA no WCAG 2.1, mas o requisito cita nível AA. | G1 | — | Registrado em RNF-008, aguarda o RU definir o critério de área de toque |
| INC-010 | RNF-009, RF-011 | O registro de entradas é Could, mas o relatório (Should) e a validação dependem dele. | G2 | — | Aberto |
| INC-011 | UI-011 | Na tela 14, os percentuais dos códigos recusados (48,9%, 26,8% e 24,3%) não correspondem a 74, 33 e 28 de 135 (54,8%, 24,4% e 20,7%), e "1,2% das leituras" deveria ser 0,9% (135 de 15.005). | G1 | — | Aberto |
| INC-012 | UI-004, UI-011, INC-003 | O relatório (tela 14) oferece o filtro Café, mas o gráfico por refeição mostra só almoço e jantar (85,7% das entradas), e o agendamento (tela 03) só oferece almoço e jantar. | G2 | — | Aberto |
| INC-013 | UI-002, UI-004, UI-005, UI-011 | Datas divergentes entre telas: no app, 05/11 é terça (telas 02, 03 e 07); no painel (tela 13), quarta; no relatório (tela 14), 03/11 é segunda. Em 2026, 03/11 é terça e 05/11 é quinta. | G1 | — | Aberto |
| INC-014 | UI-005, RN-001 | Em "Meus tickets" (tela 07), o almoço do dia seguinte aparece como "PAGO", mas o pagamento só é confirmado no dia do consumo (RN-001, tela 04). | G2 | — | Aberto |
| INC-015 | UI-013, RF-016 | A categoria "Cobrança indevida" (tela 11) não inclui "ou ticket não utilizado", como define o RF-016. | G1 | — | Aberto |
| INC-016 | UI-002, RF-002 | A tela inicial (tela 02) não mostra a categoria nem o valor da refeição, previstos no RF-002 e na UI-002. | G2 | — | Aberto |
