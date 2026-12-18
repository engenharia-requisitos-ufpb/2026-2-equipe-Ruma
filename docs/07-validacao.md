# 7. Validação dos requisitos e protótipos

## Plano
| ID | Objetivo | Participantes/perfis | Tarefas ou questões | Critérios de sucesso | Responsáveis |
|---|---|---|---|---|---|
| VAL-001 | Inspecionar os requisitos (ambiguidade, completude, verificabilidade) | Equipe | Inspeção interna em duas rodadas | Não foi registrado critério de saída antes da inspeção | Toda a equipe |
| VAL-002 | Confirmar o problema, a utilidade das funcionalidades e as restrições de uso | Usuários do RU (comunidade UFPB) | Questionário: uso do RU e tempo de fila; etapa em que mais se perde tempo; utilidade de cada funcionalidade (1 a 5) e função única; restrições de uso; pergunta aberta | Não foi registrado critério de sucesso antes da coleta | Ana Carolina Camilo |
| VAL-003 | Verificar se os usuários concluem as tarefas principais no protótipo sem ajuda | 5 estudantes usuários do RU (ao menos 1 da Categoria I) e 1 fiscal ou funcionário do RU | Entrar com a matrícula (UI-001); agendar o pagamento do ticket (UI-004); abrir o ticket do dia sem internet (UI-005); validar uma entrada como fiscal (UI-009) | Cada tarefa concluída sem ajuda por pelo menos 4 de 5 participantes; agendamento em até 7 toques após o login (referência do RNF-006) | Ruan Campelo e Ana Carolina Camilo |

## Execução e resultados
| ID | Data | Método executado | Evidência anonimizada | Resultado | Limitações | Decisão/issue |
|---|---|---|---|---|---|---|
| VAL-001 | 30/11/2026 (1ª rodada) e 11/12/2026 (2ª rodada) | Inspeção interna | [revisoes.md](../processo/revisoes.md) | 4 problemas na primeira rodada e 1 na segunda (RF-011), corrigidos ou formalizados como dúvidas | Feita pela própria equipe | REV-001 a REV-005 |
| VAL-002 | 01 a 11/12/2026 | Questionário online (Google Forms) | [Respostas anonimizadas (CSV)](evidencias/questionario-ru-respostas.csv) | Ver abaixo | Amostra por adesão: 141 de graduação, 3 de pós e 1 docente; nenhum fiscal; não houve teste de tarefa no protótipo | DEC-001, DEC-002 e DEC-006 ([decisoes.md](../processo/decisoes.md)) |

### Resultados de VAL-002
**Participantes:** 145 respostas (141 estudantes de graduação, 3 de pós-graduação, 1 docente); 141 usam o RU e 4 nunca usam (duas citaram a fila longa, uma o cardápio e uma disse que não precisa). Subsídio: 93 não recebem, 28 têm Auxílio RU com subsídio total, 22 subsídio parcial e 2 preferiram não responder. A pergunta aberta teve 68 respostas.

- **O problema existe:** 41% esperam mais de 30 minutos no pico; 84% já deixaram de comer no RU por causa da fila (33% com frequência e 50% às vezes).
- **Onde se perde tempo:** catraca 35%, fila do caixa 32%, fila da comida 25%, pagamento 8%. Caixa e pagamento somam 40%. Entre quem tem subsídio total, 18 de 28 apontaram a catraca.
- **Utilidade das funcionalidades:**

| Funcionalidade | Média (1 a 5) | Nota ≥ 4 |
|---|---|---|
| Comprar o ticket do dia pelo celular | 4,61 | 93% |
| Ver o movimento da fila em tempo real | 4,54 | 89% |
| Ver o cardápio do dia no app | 4,45 | 85% |
| Receber aviso quando o cardápio mudar | 4,35 | 82% |
| Entrar no RU com código de 4 caracteres alfanuméricos | 4,23 | 78% |
| Lembrete na hora de pagar ou validar o ticket | 4,21 | 78% |

- **Função única:** 73% escolheriam comprar o ticket pelo celular, 15% a fila em tempo real, 6% o código de 4 caracteres; as demais somaram menos de 6%.
- **Compra no mesmo dia:** 94% usariam o app, 4% talvez e 2% não. Os três "não" têm subsídio total. Entre os "talvez", há pedidos de compra semanal ou mensal, receio de perder dinheiro e desconfiança do app.
- **Restrições técnicas:** 49% nem sempre têm internet na entrada (44% às vezes e 5% raramente); 67% Android e 33% iOS; 66% preferem Pix, 19% crédito e 15% débito.
- **Cardápio:** 68% já foram surpreendidos por uma mudança.
- **Respostas abertas:** comprar o ticket antes, sem fila; demora na catraca por digitar a matrícula; organização das filas internas; capacidade física do RU (fora do alcance do software).

## Síntese
**Confirmado:** o problema das filas; a compra pelo celular como função principal; o ticket automático da Categoria I; Android, iOS, Pix e cartão.

**Ajustado:** prioridade de RF-009; novo RNF-010; coexistência de QR Code e código de validação.

**Mantido:** compra só no dia (RN-001), com atendimento parcial pelo RF-015 e encaminhamento à PRAPE/SRU (D1).

**Adiado:** fila em tempo real.

**Ainda não validado:** protótipo com usuários, valores dos RNF com o RU e regras com a PRAPE/SRU. O teste de tarefas no protótipo (VAL-003) está planejado, mas ainda não foi executado.

> Opiniões positivas não substituem testes de tarefas nem evidências de cobertura. Registrar consentimento e evitar dados sensíveis.
