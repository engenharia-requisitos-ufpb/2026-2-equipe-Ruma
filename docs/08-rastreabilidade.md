# 8. Rastreabilidade e consistência

| Necessidade / origem | Requisito | Regra | Caso de uso | Protótipo | Validação | Situação |
|---|---|---|---|---|---|---|
| Usuário / Marco I, Portaria (ENT-002) | RF-001 | — | UC-001 | UI-001 | VAL-001; VAL-003 (planejado) | A verificar |
| Sistema / Portaria UFPB nº 278/2025 (ENT-002) | RF-002 | RN-002 | UC-001 | UI-002 | VAL-004 (planejado) | A verificar |
| Usuário / Entrevistas (ENT-001) | RF-003 | RN-001, RN-003 | UC-002 | UI-003 | VAL-001, VAL-002; VAL-004 (planejado) | A verificar |
| Sistema / Marco I | RF-004 | RN-001 | UC-002 | UI-005 | VAL-002; VAL-003 (planejado) | A verificar |
| Fiscal / Marco I | RF-005 | — | UC-003 | UI-009 | VAL-002 (parcial, sem fiscais); VAL-003 (planejado) | A verificar |
| Sistema / Brainstorming (ENT-003) | RF-006 | RN-001 | UC-003 | UI-009 | VAL-003 e VAL-004 (planejados) | A verificar |
| Usuário / Marco I | RF-007 | — | UC-005 | UI-006 | VAL-002 | A verificar |
| Sistema / Marco I | RF-008 | — | UC-005, UC-006 | UI-006 | VAL-002 | A verificar |
| Sistema / Funcionária do RU (ENT-001) | RF-009 | — | UC-002, UC-003, UC-004 | — | VAL-002 | A verificar |
| Funcionário / Marco I | RF-010 | — | UC-005, UC-006 | UI-010 | VAL-004 (planejado) | A verificar |
| Funcionário / Marco I | RF-011 | — | UC-009 | UI-011 | VAL-001; VAL-003 (planejado) | A verificar |
| Sistema / Equipe (a confirmar com PRAPE/SRU) | RF-012 | RN-002 | UC-002 | UI-002 | VAL-002; VAL-003 (após ajuste de UI-002) e VAL-004 (planejados) | A verificar |
| Fiscal / Marco I | RF-013 | — | UC-003 | UI-009 | VAL-001, VAL-002; VAL-004 (planejado) | A verificar |
| Usuário / Equipe | RF-014 | RN-004 | UC-007 | UI-007 | VAL-004 (planejado) | A verificar |
| Usuário / Entrevistas (ENT-001) | RF-015 | RN-001, RN-003 | UC-004 | UI-004 | VAL-002; VAL-003 e VAL-004 (planejados) | A verificar |
| Usuário / Equipe | RF-016 | RN-006 | UC-008 | UI-008, UI-013 | VAL-003 e VAL-004 (planejados) | A verificar |
| Usuário / Equipe | RF-017 | — | — | UI-012 | VAL-003 (planejado) | A verificar |
| Fiscal / Marco I (RF-005), proposta da equipe (valor a confirmar com o RU) | RNF-001 | — | UC-003 | — | VAL-001; VAL-004 (planejado) | A verificar |
| Regra do RU (RN-001) | RNF-002 | RN-001 | UC-002, UC-003 | — | VAL-004 (planejado) | A verificar |
| Fiscal / Marco I (RF-013), questionário (VAL-002) | RNF-003 | — | UC-003 | — | VAL-001, VAL-002; VAL-004 (planejado) | A verificar |
| LGPD, Portaria e Marco I | RNF-004 | RN-003 | UC-001, UC-002, UC-004, UC-007, UC-008, UC-009 | — | VAL-004 (planejado) | A verificar |
| Sistema / Equipe (meta a confirmar com o RU) | RNF-005 | — | UC-002, UC-003 | — | VAL-004 (planejado) | A verificar |
| Usuário / Equipe (diretriz de interface, valor a confirmar com o RU) | RNF-006 | — | UC-002 | — | VAL-003 e VAL-004 (planejados) | A verificar |
| VAL-002 (67% Android, 33% iOS) | RNF-007 | — | UC-001, UC-005 | — | VAL-002; VAL-004 (planejado) | A verificar |
| Usuário / Equipe (diretriz de interface), WCAG 2.1, nível AA | RNF-008 | — | UC-001, UC-005 | — | VAL-004 (planejado) | A verificar |
| Fiscal / Marco I (RF-005), Funcionário do RU / Marco I (RF-011) | RNF-009 | — | UC-003, UC-009 | — | VAL-004 (planejado) | A verificar |
| VAL-002 (49% nem sempre têm internet na entrada) | RNF-010 | — | UC-002, UC-003 | — | VAL-002; VAL-003 (planejado) | A verificar |

## Inspeção de consistência
- [x] Todo requisito tem origem ou justificativa documentada
- [x] Todo RF importante está coberto por caso de uso ou justificativa
- [ ] Protótipos não introduzem funções sem requisito ou decisão
- [x] Regras de negócio aparecem nos fluxos relevantes (RN-005 explicitamente fora do escopo desta versão em DEC-013)
- [ ] Alterações aprovadas foram propagadas aos artefatos afetados
- [x] Relações foram conferidas, não apenas copiadas

## Problemas encontrados
A gravidade é uma estimativa a confirmar pela equipe.

| ID | Artefatos em conflito | Problema | Gravidade | Issue | Situação |
|---|---|---|---|---|---|
| INC-001 | RF-017, UC | RF-017 não tem caso de uso nem aparece na matriz casos de uso x requisitos. | G2 | — | Justificado em RF-017: consulta simples, coberta pelo CA-01 |
| INC-002 | RF-016, UC-008 | RF-016 cobre quatro categorias de problema, UC-008 só cobre reembolso. | G2 | — | Resolvido (DEC-010): UC-008 ampliado para "Reportar problema" |
| INC-003 | RNF-002, UC-002, UI-004 | O protótipo vende ticket por refeição (café, almoço, jantar), RNF-002 e UC-002 tratam um ticket por dia. | G3 | — | Resolvido (DEC-011): cada ticket vale para um dia e uma refeição específica; consumir outra refeição exige novo ticket |
| INC-004 | RF-004, UI-004, UI-011 | O protótipo mostra identificadores como RU-0511-0482 (cobrança) e RU-0711-2290 (coluna "código" do relatório), o código de validação tem 4 caracteres. | G2 | — | Resolvido (DEC-008): RU-0000-0000 identifica a cobrança; a coluna "código" da UI-011 ainda precisa ser renomeada no protótipo |
| INC-005 | UI-003, 006, 007, 008, 010 | Compra imediata, cardápio, edição, dependentes e reembolso não têm tela no protótipo. | G2 | — | Aberto |
| INC-006 | UI-011 | Tela de exportação mostra 186 códigos recusados, o relatório mostra 135. | G1 | — | Aberto |
| INC-007 | RN-005, UC-001 | Visitantes (Categoria III) não têm requisito nem fluxo de acesso (D2). | G3 | — | Resolvido (DEC-013): docentes e servidores com SIGAA entram via RF-001; visitantes e terceirizados sem SIGAA ficam fora do escopo desta versão (atendimento presencial, RN-005) |
| INC-008 | RF-001, UC-003, UC-006, UC-009 | Não há requisito para autenticação e perfis de fiscal e funcionário, o login descrito usa matrícula. | G3 | — | Resolvido (DEC-009): credencial individual com perfil atribuído pela administração do RU/SRU |
| INC-009 | RNF-008 | Área de toque é critério de nível AAA no WCAG 2.1, mas o requisito cita nível AA. | G1 | — | Registrado em RNF-008, aguarda o RU definir o critério de área de toque |
| INC-010 | RNF-009, RF-011 | O registro de entradas é Could, mas o relatório (Should) e a validação dependem dele. | G2 | — | Resolvido (DEC-012): RNF-009 elevado de Could para Should |
