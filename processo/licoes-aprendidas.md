# Reflexão coletiva e lições aprendidas

**Marco:** final  
**Data:** 16/12/2026

## Lições
- Uma regra institucional pode redefinir o escopo: a compra só no dia (RN-001) limitou a compra antecipada pedida pelos usuários (D1, RF-015).
- Inspecionar o próprio rascunho encontrou falhas que ninguém tinha visto (REV-001 a REV-005).
- Os dados dos usuários mudaram prioridades e a nossa opinião (VAL-002, MUD-001).
- Requisito vago não se testa; meta mensurável, sim (RNF-001, REV-002).
- Quem decide fora do time precisa ser consultado cedo (dúvidas D1 a D9).
- Restrições reais de uso geram requisitos: a falta de internet na entrada do RU levou ao RNF-010.
- Artefatos escritos por pessoas diferentes precisam ser conferidos em conjunto, para que nomes, valores e formatos não divirjam.

## Perguntas de reflexão
1. Qual foi a decisão mais difícil tomada coletivamente? Como foi resolvida? Manter a compra somente no dia, apesar dos pedidos de compra antecipada. A equipe manteve a regra institucional, atendeu em parte com o agendamento (RF-015) e encaminhou o pedido à PRAPE/SRU (DEC-005).
2. Que problema concreto de comunicação ou integração ocorreu? Como foi tratado? A divisão do preenchimento por número de arquivos sobrecarregou uma pessoa com a maior parte dos campos. A equipe passou a considerar o volume de campos, não só a quantidade de arquivos ([PR #2](https://github.com/engenharia-requisitos-ufpb/2026-2-equipe-Ruma/pull/2)).
3. Que contribuição de outro integrante melhorou o resultado? As entrevistas (Ana Carolina Camilo e Rebeca Belmont) e o questionário (Ana Carolina Camilo) mudaram prioridades e requisitos (ENT-001, VAL-002, DEC-001 e DEC-002).
4. Que prática de trabalho será modificada no próximo marco? Conferir nomes, valores e formatos entre artefatos antes de abrir cada PR. Responsável: toda a equipe.

## Melhorias verificáveis
| Ação | Responsável | Prazo | Como verificar |
|---|---|---|---|
| Conferir nomes, valores e formatos entre artefatos | Toda a equipe | Antes de cada PR | Divergências registradas em docs/08-rastreabilidade.md ou corrigidas no PR |
| Dividir o trabalho pelo volume de campos | Toda a equipe | Próxima divisão de tarefas | Contagem de campos por integrante antes de começar |

> Evitar avaliações pessoais ou atribuição de culpa. A autoavaliação individual e a avaliação entre pares devem ser coletadas confidencialmente fora deste repositório.
