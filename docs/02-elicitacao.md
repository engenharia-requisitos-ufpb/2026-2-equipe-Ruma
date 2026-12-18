# 2. Elicitação e análise de necessidades

Objetivo: investigar as causas das filas, levantar os requisitos dos perfis de acesso e validar as funcionalidades propostas.

## Plano
| ID | Técnica | Objetivo | Interessados | Data prevista | Responsáveis |
|---|---|---|---|---|---|
| ENT-001 | Entrevistas semiestruturadas | Identificar as causas das filas | 2 estudantes e 1 funcionária do RU | 04/11/2026 | Ana Carolina Camilo e Rebeca Belmont |
| ENT-002 | Análise documental (Portaria UFPB nº 278/2025 e regras do RU) | Levantar regras de acesso e pagamento | PRAPE/SRU (documentos) | 16/10/2026 | Hugo Ribeiro e Lara Gomes |
| ENT-003 | Brainstorming com apoio de IAGen | Levantar funcionalidades e stakeholders | Equipe | 09/11/2026 | João Bosco Duarte |
| ENT-004 | Questionário online | Priorizar por volume de respostas | Usuários do RU | 01 a 11/12/2026 | Ana Carolina Camilo |
| ENT-005 | Prototipação | Produzir protótipo para avaliação | Equipe | 05/11/2026 | Ruan Campelo |

## Evidências executadas
| ID | Técnica realizada | Data | Evidência anonimizada | Descobertas | Requisitos/decisões originados |
|---|---|---|---|---|---|
| ENT-001 | Entrevistas (cobertura parcial) | 04/11/2026 | **E1 (funcionária do RU):** por falta de atenção, as pessoas não percebem o momento de ir ao caixa. **E2 (estudante):** há muita gente para poucas filas, o horário de venda é reduzido e a compra só vale no dia; gostaria de comprar os 5 tickets da semana de uma vez. **E3 (estudante):** com 1 ou 2 caixas e atrasos no pagamento, a fila se alonga; com 3 caixas, o fluxo foi bem mais rápido; sugere comprar a própria ficha digitalmente. | Poucos caixas abertos, atrasos no pagamento, falta de atenção ao momento de ir ao caixa, venda só no dia | RF-003, RF-009, RF-015 |
| ENT-002 | Análise documental (concluída) | 08/10/2026 | [Portaria UFPB nº 278/2025](https://www.prape.ufpb.br/legislacao/legislacao-2025/) | Três categorias de acesso (portaria); pagamento na conta única (registrado no Marco I, não consta na portaria); casos omissos tratados pela SRU/PRAPE | RF-001, RF-002, RN-001 a RN-005 |
| ENT-003 | Brainstorming (concluído) | 07/10/2026 | [Foto das anotações](evidencias/brainstorming-proto-personas.jpg): grupos de usuários (pessoas que frequentam o RU, público externo e funcionários terceirizados) e duas proto-personas fictícias: uma estudante de Engenharia, que precisa de mais tempo e de organizar a rotina, e um fiscal da fila de entrada do RU, estressado e impaciente | Funcionalidades, stakeholders e proto-personas | RF-006 |
| ENT-004 | Questionário (145 respostas) | 01 a 11/12/2026 | [Respostas anonimizadas (CSV)](evidencias/questionario-ru-respostas.csv) | Ver VAL-002 em [07-validacao.md](07-validacao.md) | RNF-010, DEC-001, DEC-002 e DEC-006 |
| ENT-005 | Prototipação de alta fidelidade (concluída: 16 telas, 4 fluxos) | 11/12/2026 | [06-interfaces.md](06-interfaces.md) | Fluxos de agendamento, entrada, suporte e administração | UI-001 a UI-013 |

Os casos de uso ([05-casos-de-uso.md](05-casos-de-uso.md)) foram usados como especificação formal.

## Necessidades, conflitos e dúvidas
- Ganhar tempo na compra do ticket e na entrada (ENT-001, ENT-004): motiva RF-003, RF-004 e RF-005.
- Conflito: estudantes pedem compra antecipada, mas a regra permite compra só no dia (D1). Encaminhamento: agendar o pagamento (RF-015).

### Dúvidas em aberto
| # | Dúvida ou conflito | Quem decide |
|---|---|---|
| D1 | Estudantes pedem compra antecipada; a regra permite só no dia. A equipe propõe agendar o pagamento (RF-015). | PRAPE/SRU |
| D2 | Como entram visitantes/terceirizados sem matrícula no SIGAA e crianças sem matrícula? Proposta para dependentes: RF-014. Para esta versão, visitantes e terceirizados sem SIGAA ficam fora do escopo (DEC-013); eventual inclusão futura depende da PRAPE/SRU e SIGAA/TI. | PRAPE/SRU e SIGAA/TI |
| D3 | Categoria I tem compra de valor zero? Proposta: ticket diário automático (RF-012). | PRAPE/SRU |
| D4 | O pagamento pode ser iniciado pelo app no canal da conta única? | Setor financeiro e PRAPE |
| D5 | O fiscal valida no celular ou em leitor de catraca? O código de validação é digitado em teclado da catraca ou no dispositivo do fiscal? Há internet estável? | RU e SIGAA/TI |
| D6 | Como a confirmação do pagamento e a lista da Categoria I chegam ao RUMA? | SIGAA/TI e financeiro |
| D7 | Quantos usuários simultâneos no pico e por quanto tempo guardar os registros? | RU e PRAPE/SRU |
| D8 | Procedimento de confirmação de elegibilidade de dependentes. Sugestão: consulta à relação de dependentes homologados via SIGAA (modelo dos editais do Auxílio RU Parentalidade, crianças de até 12 anos) ou aprovação manual pela PRAPE/SRU em painel administrativo. | PRAPE/SRU |
| D9 | Cada ticket vale para uma refeição específica (café da manhã, almoço ou jantar, DEC-011). Como ficam os horários de cada refeição, o limite de expiração (hoje 23h59, RNF-002) e o ticket automático da Categoria I (RF-012: um por refeição ou um por dia)? O questionário só perguntou sobre almoço e jantar. | RU e PRAPE/SRU |

**Atenção:** diferenciar técnicas planejadas de técnicas efetivamente executadas. Não anexar entrevistas com dados pessoais sem consentimento e controle de acesso.
