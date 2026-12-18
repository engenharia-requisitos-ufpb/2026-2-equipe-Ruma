# Revisões cruzadas

| ID | Data | Artefato | Autor da proposta | Revisor | Problema e evidência | Ação/justificativa | PR |
|---|---|---|---|---|---|---|---|
| REV-001 | 30/11/2026 | RF-003, RN-003 | Equipe (texto do Marco I) | Equipe (inspeção interna, 1ª rodada, VAL-001) | "Compra via Pix ou cartão" — ambiguidade: não diz quem processa o pagamento (severidade alta) | Corrigido: canal institucional | [PR #1](https://github.com/engenharia-requisitos-ufpb/2026-2-equipe-Ruma/pull/1), [PR #2](https://github.com/engenharia-requisitos-ufpb/2026-2-equipe-Ruma/pull/2) |
| REV-002 | 30/11/2026 | RNF-001 | Equipe (texto do Marco I) | Equipe (inspeção interna, 1ª rodada, VAL-001) | "Reduz o tempo de validação" — não verificável (média) | Corrigido: até 4 s em 90% das tentativas | [PR #5](https://github.com/engenharia-requisitos-ufpb/2026-2-equipe-Ruma/pull/5) |
| REV-003 | 30/11/2026 | RF-001 | Equipe (texto do Marco I) | Equipe (inspeção interna, 1ª rodada, VAL-001) | "Login com matrícula institucional" — incompletude: não cobre Categoria III nem crianças (média) | Formalizado como dúvida D2 | [PR #1](https://github.com/engenharia-requisitos-ufpb/2026-2-equipe-Ruma/pull/1), [PR #2](https://github.com/engenharia-requisitos-ufpb/2026-2-equipe-Ruma/pull/2) |
| REV-004 | 30/11/2026 | RNF-003, RF-013 | Equipe (texto do Marco I) | Equipe (inspeção interna, 1ª rodada, VAL-001) | Matrícula digitada como alternativa — incompletude: não diz quando vale (média) | Corrigido em RNF-003 | [PR #5](https://github.com/engenharia-requisitos-ufpb/2026-2-equipe-Ruma/pull/5) |
| REV-005 | 11/12/2026 | RF-011 | Equipe (texto do Marco I) | Equipe (inspeção interna, 2ª rodada, VAL-001) | "Gerar relatórios de uso" — não verificável: não diz quais dados nem período (média) | Corrigido: indicadores, período e formato definidos | [PR #4](https://github.com/engenharia-requisitos-ufpb/2026-2-equipe-Ruma/pull/4) |

## Nota sobre revisões de PRs
Os registros `REV-001` a `REV-005` documentam os defeitos encontrados nas duas rodadas de inspeção interna (`VAL-001`). Nas revisões cruzadas feitas nos Pull Requests do GitHub, os PRs #4, #5 e #6 foram aprovados por outro integrante; os PRs #1, #2, #3 e #7 foram integrados sem revisão registrada e aguardam revisão posterior nos próprios PRs. Essas revisões individuais não foram transcritas nesta tabela.

## Checklist do revisor (aplicado na inspeção VAL-001)
- [x] Clareza e ausência de ambiguidades (REV-001)
- [x] Completude e tratamento de exceções (REV-003, REV-004)
- [x] Verificabilidade e critérios de aceitação (REV-002, REV-005)
- [ ] Consistência com artefatos relacionados (inconsistências abertas registradas em [08-rastreabilidade.md](../docs/08-rastreabilidade.md): INC-005 e INC-006, além do ajuste pendente no Figma de INC-004)
- [x] Rastreabilidade e impacto atualizados
- [x] Feedback específico, respeitoso e acionável

> Revisão não é apenas aprovação: registrar ao menos uma verificação concreta, inclusive quando não houver defeitos.
