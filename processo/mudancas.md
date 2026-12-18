# Mudanças e tratamento de feedback

| ID | Origem | Solicitação | Decisão e justificativa | Impacto nos artefatos | Responsável | Issue/PR | Estado |
|---|---|---|---|---|---|---|---|
| MUD-001 | VAL-002 | Rever prioridade do lembrete (RF-009) | Aceita: Should para Could (menor média) | RF-009 | Hugo Ribeiro | [PR #4](https://github.com/engenharia-requisitos-ufpb/2026-2-equipe-Ruma/pull/4) | Aplicada (PR #4 mergeado) |
| MUD-002 | VAL-002 | Ver o ticket sem internet | Aceita: novo RNF-010 | RNF-010, UC-002, UC-003 | Lara Gomes | [PR #5](https://github.com/engenharia-requisitos-ufpb/2026-2-equipe-Ruma/pull/5) | Aplicada (PR #5 mergeado) |
| MUD-003 | Equipe | Evitar digitação da matrícula na catraca | Aceita: QR Code e código de 4 caracteres coexistem | RF-004, RF-005, UC-003 | João Bosco Duarte | [PR #1](https://github.com/engenharia-requisitos-ufpb/2026-2-equipe-Ruma/pull/1) | Aplicada (PR #1 mergeado) |
| MUD-004 | VAL-002 | Compra antecipada, semanal ou mensal | Atendida em parte pelo agendamento (regra institucional); encaminhada à PRAPE/SRU | RF-015, UC-004 | Hugo Ribeiro | [PR #4](https://github.com/engenharia-requisitos-ufpb/2026-2-equipe-Ruma/pull/4) | Atendida em parte (PR #4 mergeado); aguarda PRAPE/SRU |
| MUD-005 | VAL-002 | Ver a fila em tempo real | Adiada: o RUMA não mede a fila externa | RF-011 | Hugo Ribeiro | [PR #4](https://github.com/engenharia-requisitos-ufpb/2026-2-equipe-Ruma/pull/4) | Adiada |
| MUD-006 | Professora | Gerar relatórios de uso | Aceita: RF-011 de Won't para Should | RF-011, UC-009 | Hugo Ribeiro | [PR #4](https://github.com/engenharia-requisitos-ufpb/2026-2-equipe-Ruma/pull/4) | Aplicada (PR #4 mergeado) |
| MUD-007 | Rastreabilidade (INC-002) | Cobrir no caso de uso todas as categorias do RF-016 | Aceita: UC-008 ampliado para "Reportar problema" (DEC-010) | UC-008, RF-016, 05-casos-de-uso.md | Ana Carolina Camilo | [PR #7](https://github.com/engenharia-requisitos-ufpb/2026-2-equipe-Ruma/pull/7) | Aplicada (PR #7 mergeado) |
| MUD-008 | Rastreabilidade (INC-003) | Alinhar validade do ticket por dia e refeição específica | Aceita: cada ticket vale para um dia e uma refeição específica; outra refeição exige novo ticket (DEC-011) | 01-visao.md, RN-001, RF-003, RF-004, RF-006, RF-012, RF-015, RNF-002, UC-002, UC-003, UC-004 | Hugo Ribeiro | A vincular ao PR | Aplicada localmente (aguarda PR) |
| MUD-009 | Rastreabilidade (INC-010) | Alinhar prioridade do RNF-009 ao RF-011 | Aceita: RNF-009 elevado de Could para Should (DEC-012) | 03-requisitos.md, RNF-009 | Hugo Ribeiro | A vincular ao PR | Aplicada localmente (aguarda PR) |
| MUD-010 | Rastreabilidade (INC-007) | Definir tratamento de visitantes e terceirizados sem SIGAA (RN-005, D2) | Aceita: docentes e servidores com SIGAA entram via RF-001; visitantes e terceirizados sem SIGAA ficam fora do escopo desta versão (DEC-013) | 01-visao.md, 02-elicitacao.md, RN-005, RF-001, RF-003, 08-rastreabilidade.md | Hugo Ribeiro | A vincular ao PR | Aplicada localmente (aguarda PR) |
| MUD-011 | Consistência (RNF-004 / RF-016) | Reconciliar dados de suporte e fotos opcionais do RF-016 com a lista de dados permitidos do RNF-004 | Aceita: relatos, protocolos e anexos fotográficos voluntários incluídos no RNF-004, retidos pelo prazo de atendimento e sem dados bancários/de cartão (DEC-014) | 03-requisitos.md, RNF-004, RF-016, UC-008, 08-rastreabilidade.md | Hugo Ribeiro | A vincular ao PR | Aplicada localmente (aguarda PR) |

## Mudanças não realizadas
- **Compra antecipada:** a regra do RU só permite compra no dia (RN-001). Efeito: parte dos pedidos fica sem atendimento completo.
- **Fila em tempo real:** não entra nesta versão. Efeito: o usuário não sabe o tamanho da fila antes de ir.
- **Acesso no app para visitantes e terceirizados sem SIGAA:** fora do escopo desta versão (DEC-013, D2). Efeito: esses usuários continuam utilizando o fluxo presencial com autorização da PRAPE/SRU (RN-005).
- **Ampliação física do RU, número de caixas e catracas, fila da comida:** fora do alcance do software; a fila pode persistir por capacidade.
