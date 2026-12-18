# 1. Visão e contexto do produto

## 1.1 Problema e motivação
O RUMA é um aplicativo que busca reduzir a fila do Restaurante Universitário (RU) da UFPB na compra do ticket e na validação da entrada: o usuário compra o ticket pelo celular e entra com o QR Code ou com o código de validação apresentados no aplicativo.

Evidências (questionário com 145 respostas, das quais 141 de usuários do RU; entrevistas com dois estudantes e uma funcionária do RU):

- 58 dos 141 usuários relatam filas superiores a 30 minutos no horário de pico.
- 118 pessoas já deixaram de comer no RU por causa da fila.
- A matrícula é digitada manualmente na catraca, etapa apontada como a que mais consome tempo (50 respondentes), com relatos de lentidão por esquecimento ou erro de digitação.
- A compra do ticket é apenas presencial.
- Não há aviso prévio sobre mudanças no cardápio; 68,1% (96) já foram surpreendidos.
- Causas apontadas nas entrevistas: poucos caixas abertos (1 ou 2, dependendo do dia), atrasos no pagamento, falta de atenção ao momento de ir ao caixa e venda restrita ao dia do consumo.

## 1.2 Objetivos e resultados esperados
- Reduzir a fila do RU na compra do ticket e na validação da entrada.
- Permitir compra pelo celular e entrada por QR Code ou código de validação.
- Metas verificáveis do produto: validação em até 4 s em 90% das tentativas (RNF-001) e compra em até 7 toques após o login (RNF-006).
- Meta de redução da fila: reduzir de 41% (VAL-002) para no máximo 20% a parcela de usuários que esperam mais de 30 minutos no horário de pico, medida pela mesma pergunta do questionário aplicada 3 meses após a implantação.

## 1.3 Interessados e perfis de usuário
| Interessado | Necessidade | Participação na elicitação/validação |
|---|---|---|
| Estudantes | Comprar o ticket e entrar no RU sem perder o intervalo; saber o cardápio | ENT-001, ENT-004 / VAL-002 |
| Fiscais de entrada do RU | Validar rápido e sem erros, com menos reclamações na fila | Nenhum fiscal participou; na ENT-001 foi entrevistada apenas uma funcionária do caixa do RU. O perfil aparece só como proto-persona (ENT-003) |
| Funcionários / administração do RU | Atualizar o cardápio e acompanhar vendas e entradas | ENT-001 (uma funcionária do RU) |
| Rede acadêmica (docentes, servidores, terceirizados, visitantes) | Acessar o RU como Categoria III | VAL-002 (1 docente) |
| PRAPE / Superintendência dos RUs (SRU) | Regras de acesso, subsídio, dependentes e reembolso | Não consultada; decide as dúvidas D1 a D4, D7 e D8 ([02-elicitacao.md](02-elicitacao.md)) |
| Setor financeiro (conta única) | Recebimento dos pagamentos pelo canal institucional | Não consultado; decide as dúvidas D4 e D6 ([02-elicitacao.md](02-elicitacao.md)) |
| SIGAA/TI | Integração de autenticação e dados | Não consultado; decide as dúvidas D2, D5 e D6 ([02-elicitacao.md](02-elicitacao.md)) |
| Equipe de desenvolvimento | Requisitos claros e verificáveis | ENT-003, ENT-005 / VAL-001 |

## 1.4 Perspectiva do produto
**Incluído:** o RUMA liga o aplicativo ao backend e ao canal de pagamento da instituição (PRAPE/SRU). A compra e o pagamento (Pix ou cartão) acontecem nesse canal, e o ticket é liberado quando o sistema bancário confirma. Principais funcionalidades: login pelo SIGAA e identificação da categoria; compra ou agendamento do pagamento; ticket com QR Code e código de validação, visível sem internet; validação na entrada com foto e contingência por matrícula; cardápio e avisos; dependentes; relato de problemas e reembolso; relatórios de uso; localização e horários do RU.

![Diagrama de contexto do RUMA](evidencias/diagrama-contexto.png)

**Excluído:**

- Retenção ou armazenamento de dados de pagamento e decisão sobre valores.
- Compra antecipada de ticket (há apenas agendamento da autorização do pagamento).
- Fluxo para o público em geral e para visitantes ou terceirizados da Categoria III sem credencial no SIGAA (atendidos pelo fluxo presencial com autorização da PRAPE/SRU, conforme RN-005 e DEC-013).
- Fila em tempo real (avaliar em versão futura, com base nos dados de RF-011).
- Ampliação física do RU, número de caixas e catracas e organização da fila da comida.

## 1.5 Descrição dos usuários do produto
O RUMA atende a três grandes grupos da rede acadêmica da UFPB.

- **Estudantes:** usuários principais, que compram o ticket e entram no RU.
- **Funcionários do RU:** fiscais de entrada e equipe administrativa que atualiza o cardápio.
- **Rede acadêmica (servidores, docentes, terceirizados e visitantes):** usuários da Categoria III, sem subsídio. Docentes e servidores com credencial institucional no SIGAA utilizam o login institucional (RF-001); visitantes e terceirizados sem vínculo no SIGAA ficam fora do escopo desta versão (RN-005, DEC-013, D2).

### Ana, a estudante (usuária principal)
Ana tem 22 anos, estuda Engenharia na UFPB e almoça no RU quase todos os dias. Quer ganhar tempo, organizar a rotina e concluir o curso com saúde. Hoje perde boa parte do intervalo entre aulas nas filas e muitas vezes só descobre na hora que o cardápio mudou. Com o RUMA, compra o ticket da refeição pelo celular, entra com o código e consulta o cardápio antes de sair da aula.

### Ruan, o fiscal de entrada
Ruan tem 32 anos e é funcionário terceirizado na entrada do RU. Fica estressado nos horários de pico: lida com erros e lentidão e ouve as reclamações da fila. Com o RUMA, lê o QR Code apresentado pelo usuário, ou aguarda que ele digite o código de validação, e recebe na tela, de imediato, a resposta "liberado" ou a recusa com o motivo.

### Funcionário / administração do RU
Perfil administrativo que atualiza o cardápio, acompanha as vendas e o movimento de entradas por relatórios de uso (RF-011) e, quando necessário, apoia o fiscal na validação pela matrícula digitada (RF-013).

### Categorias de acesso (Portaria UFPB nº 278/2025)
| Categoria | Subsídio | Quem se enquadra |
|---|---|---|
| I | Total | Estudantes de nível Técnico, Graduação e Pós-Graduação Stricto Sensu com Auxílio RU; crianças com Auxílio RU Parentalidade |
| II | Parcial (60%) | Estudantes regulares de cursos presenciais de Graduação e Pós-Graduação Stricto Sensu, exceto os da Categoria I |
| III | Sem subsídio | Servidores técnico-administrativos, docentes, terceirizados e visitantes com autorização prévia da UFPB |

## 1.6 Glossário
| Termo | Definição |
|---|---|
| RU | Restaurante Universitário da UFPB |
| Ticket | Autorização de uso único para uma entrada em uma refeição específica (café da manhã, almoço ou jantar) no RU, válida na data de emissão (DEC-011) |
| Código | Identificador de uso único do ticket, apresentado como QR Code ou como código de validação |
| Código de validação | Código de 4 caracteres alfanuméricos digitado pelo usuário na entrada |
| Identificador da cobrança | Identificador da transação de pagamento, no formato RU-0000-0000; não é usado na entrada (DEC-008) |
| Categoria de acesso | Classificação I, II ou III que define o subsídio |
| PRAPE | Pró-Reitoria de Assistência e Promoção ao Estudante; órgão responsável pelas regras de acesso e pelo canal de pagamento, junto com a SRU |
| SRU | Superintendência dos Restaurantes Universitários |
| SIGAA | Sistema acadêmico da UFPB que autentica o usuário e fornece matrícula, categoria e foto |
| Canal de pagamento institucional | Canal da PRAPE/SRU que processa o pagamento na conta única |
| Fiscal de entrada | Funcionário que valida o ticket na entrada do RU |
| Contingência | Liberação pela matrícula digitada quando o app ou a internet falham |
