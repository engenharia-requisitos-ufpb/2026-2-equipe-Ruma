# 5. Modelagem e casos de uso

## Diagrama
![Diagrama de casos de uso do RUMA](evidencias/diagrama-casos-de-uso.png)

UC-004 estende UC-002.

## Catálogo
| ID | Objetivo do ator | Atores | RF relacionados | Especificação |
|---|---|---|---|---|
| UC-001 | Autenticar-se | Usuário (principal), SIGAA | RF-001, RF-002 | [UC-001.md](casos-de-uso/UC-001.md) |
| UC-002 | Comprar ou obter o ticket | Usuário (principal), canal de pagamento institucional | RF-003, RF-004, RF-009, RF-012 | [UC-002.md](casos-de-uso/UC-002.md) |
| UC-003 | Validar entrada | Fiscal de entrada (principal), Usuário | RF-005, RF-006, RF-009, RF-013 | [UC-003.md](casos-de-uso/UC-003.md) |
| UC-004 | Agendar autorização de pagamento | Usuário das categorias II ou III, canal de pagamento | RF-015, RF-009 | [UC-004.md](casos-de-uso/UC-004.md) |
| UC-005 | Consultar cardápio | Usuário | RF-007, RF-008, RF-010 | [UC-005.md](casos-de-uso/UC-005.md) |
| UC-006 | Atualizar cardápio | Funcionário do RU (principal) | RF-008, RF-010 | [UC-006.md](casos-de-uso/UC-006.md) |
| UC-007 | Cadastrar dependente | Usuário (principal), PRAPE/SRU | RF-014 | [UC-007.md](casos-de-uso/UC-007.md) |
| UC-008 | Reportar problema (inclui reembolso) | Usuário (principal), Funcionário do RU, PRAPE/SRU | RF-016 | [UC-008.md](casos-de-uso/UC-008.md) |
| UC-009 | Gerar relatório de uso | Funcionário do RU (principal) | RF-011 | [UC-009.md](casos-de-uso/UC-009.md) |

## Cobertura
Os nove casos de uso do diagrama estão especificados, começando pelos essenciais (UC-001 a UC-003). Lacuna: RF-017 não tem caso de uso (INC-001, justificado em RF-017). O UC-008 foi ampliado para cobrir todas as categorias do RF-016 (INC-002, DEC-010).