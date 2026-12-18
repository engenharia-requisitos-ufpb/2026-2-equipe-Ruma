# 7. Validação dos requisitos e protótipos

## Plano
| ID | Objetivo | Participantes/perfis | Tarefas ou questões | Critérios de sucesso | Responsáveis |
|---|---|---|---|---|---|
| VAL-001 | Inspecionar os requisitos (ambiguidade, completude, verificabilidade) | Equipe | Inspeção interna em duas rodadas | Não foi registrado critério de saída antes da inspeção | Toda a equipe |
| VAL-002 | Confirmar o problema, a utilidade das funcionalidades e as restrições de uso | Usuários do RU (comunidade UFPB) | Questionário: uso do RU e tempo de fila; etapa em que mais se perde tempo; utilidade de cada funcionalidade (1 a 5) e função única; restrições de uso; pergunta aberta | Não foi registrado critério de sucesso antes da coleta | Ana Carolina Camilo |
| VAL-003 | Verificar se os usuários concluem as tarefas principais no protótipo sem ajuda | 5 estudantes usuários do RU (1 da Categoria I e 4 da Categoria II), 1 fiscal de entrada e 1 funcionário administrativo do RU | **Estudantes:** entrar com a matrícula (UI-001); para Categoria II, agendar o pagamento do ticket (UI-004, usado como referência enquanto UI-003 segue sem tela em INC-005); para Categoria I, conferir o ticket diário automático em UI-002 (após ajuste do protótipo); abrir o ticket do dia em cenário offline simulado (UI-005); consultar localização/horários (UI-012) e reportar um problema (UI-013). **Fiscal:** conferir e confirmar/recusar entrada na tela do fiscal (UI-009). **Funcionário administrativo:** gerar e exportar relatório de uso (UI-011) | **Estudantes:** cada tarefa comum concluída sem ajuda por pelo menos 4 de 5 participantes; agendamento concluído sem ajuda por pelo menos 3 de 4 participantes da Categoria II em até 7 toques após o login (adaptado do RNF-006 enquanto UI-003 não tem tela); ticket automático acessado sem ajuda pelo participante da Categoria I. **Fiscal e funcionário:** conclusão sem ajuda das respectivas tarefas (UI-009 e UI-011), sem erro crítico de compreensão | Ruan Campelo e Ana Carolina Camilo |
| VAL-004 | Validar regras institucionais, dúvidas em aberto (D1 a D8) e metas numéricas dos RNF | Representantes da administração do RU, PRAPE/SRU, SIGAA/TI e setor financeiro | Revisão guiada das dúvidas D1 a D8 ([02-elicitacao.md](02-elicitacao.md)), das regras RN-001 a RN-006 ([04-regras-negocio.md](04-regras-negocio.md)) e das metas propostas nos RNF-001 a RNF-009 | Todas as dúvidas D1 a D8 com decisão formal registrada; metas dos RNF confirmadas ou ajustadas pelos órgãos responsáveis | Toda a equipe |

## Execução e resultados
| ID | Data | Método executado | Evidência anonimizada | Resultado | Limitações | Decisão/issue |
|---|---|---|---|---|---|---|
| VAL-001 | 30/11/2026 (1ª rodada) e 11/12/2026 (2ª rodada) | Inspeção interna | [revisoes.md](../processo/revisoes.md) | 4 problemas na primeira rodada e 1 na segunda (RF-011), corrigidos ou formalizados como dúvidas | Feita pela própria equipe | REV-001 a REV-005 |
| VAL-002 | 01 a 11/12/2026 | Questionário online (Google Forms) | [Respostas anonimizadas (CSV)](evidencias/questionario-ru-respostas.csv) | Ver abaixo | Amostra por adesão: 141 de graduação, 3 de pós e 1 docente; nenhum fiscal; não houve teste de tarefa no protótipo; o CSV exportado não contém coluna de termo de consentimento (coleta voluntária e anônima, sem dados identificáveis) | DEC-001, DEC-002 e DEC-006 (também reforçou DEC-003, DEC-004, DEC-005 e DEC-008 em [decisoes.md](../processo/decisoes.md)); MUD-001, MUD-002, MUD-004 e MUD-005 ([mudancas.md](../processo/mudancas.md)) |
| VAL-003 | Não executado (planejado) | Teste de tarefas no protótipo (Figma) | — | Pendente de execução | Antes da execução, requer completar lacunas do protótipo (tela de compra UI-003 em INC-005; estado da Categoria I em UI-002; digitação de código/matrícula em UI-009) e coletar consentimento prévio dos participantes | INC-005 ([08-rastreabilidade.md](08-rastreabilidade.md)) |
| VAL-004 | Não executado (planejado) | Revisão com interessados institucionais | — | Pendente de agendamento com RU, PRAPE/SRU, SIGAA/TI e setor financeiro | Órgãos institucionais ainda não foram consultados durante o período da disciplina (ver [01-visao.md](01-visao.md)) | D1 a D8 ([02-elicitacao.md](02-elicitacao.md)) |

### Resultados de VAL-002
**Participantes:** 145 respostas (141 estudantes de graduação, 3 de pós-graduação, 1 docente); 141 usam o RU e 4 nunca usam (duas citaram a fila longa, uma o cardápio e uma disse que não precisa). Subsídio: 93 não recebem, 28 têm Auxílio RU com subsídio total, 22 subsídio parcial e 2 preferiram não responder. A pergunta aberta teve 68 respostas. Os percentuais e médias abaixo foram calculados sobre os **141 respondentes que usam o RU** (os 4 que responderam "Nunca" não responderam às questões de uso).

- **O problema existe:** 41% (58/141) esperam mais de 30 minutos no pico; 84% (118/141) já deixaram de comer no RU por causa da fila — 33% (47/141) com frequência e 50% (71/141) às vezes (a diferença de 1 ponto percentual na soma decorre de arredondamento: 33,3% + 50,4% = 83,7%).
- **Onde se perde tempo:** catraca 35% (50/141), fila do caixa 32% (45/141), fila da comida 25% (35/141), pagamento 8% (11/141). Caixa e pagamento somam 40% (56/141). Entre quem tem subsídio total, 18 de 28 apontaram a catraca.
- **Utilidade das funcionalidades:**

| Funcionalidade (enunciado do questionário) | Média (1 a 5) | Nota ≥ 4 |
|---|---|---|
| Comprar o ticket do dia pelo celular | 4,61 | 93% (131/141) |
| Ver o movimento da fila em tempo real | 4,54 | 89% (126/141) |
| Ver o cardápio do dia no app | 4,45 | 85% (120/141) |
| Receber aviso quando o cardápio mudar | 4,35 | 82% (115/141) |
| Entrar no RU com um código gerado de 4 caracteres *(especificado no SRS como alfanumérico)* | 4,23 | 78% (110/141) |
| Receber lembrete na hora de pagar ou validar o ticket | 4,21 | 78% (110/141) |

- **Função única:** 73% (103/141) escolheriam comprar o ticket pelo celular, 15% (21/141) a fila em tempo real, 6% (9/141) o código de 4 caracteres; as demais somaram menos de 6% (8/141).
- **Compra no mesmo dia:** 94% (132/141) usariam o app, 4% (6/141) talvez e 2% (3/141) não. Os três "não" têm subsídio total. Entre os "talvez", há pedidos de compra semanal ou mensal, receio de perder dinheiro e desconfiança do app.
- **Restrições técnicas:** 49% (69/141) nem sempre têm internet na entrada — 44% (62/141) às vezes e 5% (7/141) raramente; 67% (94/141) Android e 33% (47/141) iOS; 66% (93/141) preferem Pix, 19% (27/141) crédito e 15% (21/141) débito.
- **Cardápio:** 68% (96/141) já foram surpreendidos por uma mudança.
- **Respostas abertas:** comprar o ticket antes, sem fila; demora na catraca por digitar a matrícula; organização das filas internas; capacidade física do RU (fora do alcance do software).

## Síntese
**Confirmado / reforçado:** o problema das filas; a compra pelo celular como função principal; o ticket automático da Categoria I; a coexistência de QR Code e código de validação (decidida em DEC-003 e reforçada pelo questionário); Android, iOS, Pix e cartão (DEC-004).

**Ajustado:** prioridade de RF-009 (Should para Could, DEC-001/MUD-001); novo RNF-010 para exibição offline do ticket (DEC-002/MUD-002).

**Mantido:** compra só no dia (RN-001), com atendimento parcial pelo RF-015 e encaminhamento à PRAPE/SRU (D1, DEC-005/MUD-004).

**Adiado:** fila em tempo real (DEC-006/MUD-005).

**Ainda não validado:** protótipo com usuários (`VAL-003`, planejado e pendente de execução); regras institucionais, dúvidas D1 a D8 e metas numéricas dos RNF com o RU, PRAPE/SRU, SIGAA/TI e setor financeiro (`VAL-004`, planejado e pendente de execução).

**Consentimento e privacidade:** os dados de `VAL-002` foram publicados de forma anonimizada, sem nomes, e-mails ou matrículas; não houve coluna de consentimento registrada no CSV exportado. Para `VAL-003` e `VAL-004`, o protocolo prevê coleta prévia de consentimento e anonimização de registros antes da inclusão no repositório.

> Opiniões positivas não substituem testes de tarefas nem evidências de cobertura. Registrar consentimento e evitar dados sensíveis.
