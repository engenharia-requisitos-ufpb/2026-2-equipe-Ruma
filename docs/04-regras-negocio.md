# 4. Regras de negócio

| ID | Regra | Origem | Requisitos afetados | Exceções |
|---|---|---|---|---|
| RN-001 | Cada ticket é emitido somente no dia do consumo e vale para uma refeição específica (café da manhã, almoço ou jantar); não há compra antecipada, e consumir outra refeição exige um novo ticket (DEC-011). O usuário pode agendar a autorização do pagamento no banco (RF-015). | Regra do RU (ENT-002); a limitação a uma refeição específica é decisão da equipe (DEC-011), a confirmar com o RU (D9) | RF-003, RF-004, RF-006, RF-015, RNF-002 | — |
| RN-002 | Categorias e valores: I (subsídio total), II (60% de subsídio), III (sem subsídio). | Portaria UFPB nº 278/2025 (ENT-002) | RF-002, RF-012 | — |
| RN-003 | O pagamento é processado pelo canal e pela conta única da instituição (PRAPE/SRU); o RUMA integra o app, mas não retém, não armazena dados de pagamento nem decide valores. | Marco I (a portaria não trata da conta) | RF-003, RF-015, RNF-004 | — |
| RN-004 | Casos não previstos (cônjuges, dependentes) são tratados pela SRU com a PRAPE; o RUMA não cria critérios de acesso. | Portaria UFPB nº 278/2025 | RF-014 | — |
| RN-005 | O único acesso externo é o de visitantes (Categoria III), com autorização prévia da UFPB. | Portaria UFPB nº 278/2025 | Fora do escopo desta versão do RUMA (DEC-013, INC-007); segue pelo fluxo presencial com autorização da PRAPE/SRU (D2) | — |
| RN-006 | Os critérios, prazos, a decisão e a execução de reembolsos, aplicáveis apenas a tickets não utilizados e cobranças indevidas, são de responsabilidade exclusiva da PRAPE/SRU; o RUMA apenas registra e encaminha o pedido. | Proposta da equipe, a confirmar | RF-016 | Prazos e critérios em aberto, a definir pela PRAPE/SRU |

> Regras de negócio descrevem políticas/restrições do domínio; requisitos funcionais descrevem o comportamento do sistema para aplicá-las.
