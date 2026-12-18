# 6. Interfaces e protótipos

Protótipo no Figma: [RUMA, protótipo](https://www.figma.com/design/L4sXsmXw0SIRCL7AnyOd4S/RUMA-%E2%80%94-Prot%C3%B3tipo?node-id=7-4). As 16 telas estão organizadas em quatro fluxos, com a mesma numeração do Figma.

| Tela/fluxo | Objetivo | Requisitos atendidos | Link/arquivo | Estado da validação |
|---|---|---|---|---|
| UI-001 | Login: matrícula, senha e mensagens de erro (Usuário) | RF-001 | Figma 01 | Planejada (VAL-003) |
| UI-002 | Início: categoria, valor, ticket do dia e acesso às demais telas (Usuário) | RF-002, RF-012 | Figma 02 | Pendente (incluir fluxo Categoria I para VAL-003) |
| UI-003 | Compra: valor, Pix ou cartão, situação do pagamento (Usuário) | RF-003 | Sem tela (INC-005) | Pendente (sem tela — INC-005) |
| UI-004 | Agendamento: dia do consumo, valor e encaminhamento ao banco (Usuário) | RF-015 | Figma 03–06 | Planejada (VAL-003) |
| UI-005 | Ticket do dia: QR Code e código de validação (Usuário) | RF-004, RNF-010 | Figma 07–08 | Planejada (VAL-003) |
| UI-006 | Cardápio do dia e aviso de alteração (Usuário) | RF-007, RF-008 | Sem tela (INC-005) | Pendente (sem tela — INC-005) |
| UI-007 | Dependentes: cadastro e consentimento (Usuário) | RF-014 | Sem tela (INC-005) | Pendente (sem tela — INC-005) |
| UI-008 | Reembolso: pedido (Usuário) | RF-016 | Sem tela (INC-005) | Pendente (sem tela — INC-005) |
| UI-009 | Validação: leitura do QR Code, código de validação, resultado e matrícula (Fiscal) | RF-005, RF-006, RF-013 | Figma 09 (parcial: sem digitação de código ou matrícula) | Planejada (VAL-003, parcial) |
| UI-010 | Edição do cardápio (Funcionário do RU) | RF-010 | Sem tela (INC-005) | Pendente (sem tela — INC-005) |
| UI-011 | Relatórios: períodos, filtros, indicadores e exportação (Funcionário do RU) | RF-011 | Figma 13–16 | Planejada (VAL-003) |
| UI-012 | Localização das unidades do RU e horários (Usuário) | RF-017 | Figma 10 | Planejada (VAL-003) |
| UI-013 | Relato de problema e protocolo (Usuário) | RF-016 | Figma 11–12 | Planejada (VAL-003) |

## Fluxos do protótipo

### A · Agendar e pagar (telas 01–06)
RF-001, RF-002, RF-003, RF-015, RN-001.

![Telas 01 a 06](evidencias/prototipo-a-agendar-pagar.png)

### B · No dia da refeição (telas 07–09)
RF-004, RF-005, RNF-010.

![Telas 07 a 09](evidencias/prototipo-b-dia-refeicao.png)

### C · Localização e suporte (telas 10–12)
RF-016, RF-017.

![Telas 10 a 12](evidencias/prototipo-c-localizacao-suporte.png)

### D · Administração do RU (telas 13–16)
RF-011.

![13 — Painel do dia](evidencias/prototipo-13-painel-dia.png)

![14 — Relatório de uso](evidencias/prototipo-14-relatorio.png)

![15 — Exportar relatório](evidencias/prototipo-15-exportar.png)

![16 — Confirmação da exportação](evidencias/prototipo-16-confirmacao.png)

## Diretrizes
- Até 7 toques do login à compra (RNF-006).
- Contraste e área de toque conforme WCAG 2.1 AA (RNF-008).
- Android 10+ e iOS 15+ (RNF-007).
- O resultado da validação não deve depender apenas de cor.
- Privacidade: não armazenar dados de pagamento (RNF-004).

## Interfaces com sistemas externos
- **SIGAA:** autenticação, dados de matrícula e foto do perfil.
- **Canal de pagamento institucional:** solicitação de compra e confirmação do pagamento.
- **PRAPE/SRU:** lista diária da Categoria I, elegibilidade de dependentes e decisões de reembolso.

A forma técnica dessas integrações depende do SIGAA/TI e do setor financeiro (D4 e D6).

## Interfaces de hardware
Câmera do dispositivo do fiscal ou leitor na catraca para o QR Code, e teclado na catraca ou no dispositivo do fiscal para o código de validação (D5).

## Lacunas e divergências
- Sem tela: compra imediata, cardápio, edição do cardápio, dependentes e reembolso (INC-005).
- Os itens de navegação "Perfil" (app) e "Tickets", "Validações" e "Chamados" (painel administrativo) não têm tela própria nem requisito explícito.
- Demais divergências em [08-rastreabilidade.md](08-rastreabilidade.md).

> Não adicionar dados reais identificáveis em capturas de tela ou links públicos.
