# 3. Catálogo de requisitos

Preencher as fichas individuais em `docs/requisitos/` copiando `RF-MODELO.md` ou `RNF-MODELO.md` e renomeando. **Não usar o arquivo modelo como requisito real.**

"Código" é o identificador de uso único do ticket, apresentado de duas formas que coexistem: o QR Code, lido pelo fiscal, e o código de validação de 4 caracteres alfanuméricos, digitado pelo usuário na entrada. As duas formas correspondem ao mesmo ticket, e o uso de uma invalida a outra.

## Funcionais
| ID | Nome | Prioridade | Status | Origem | Arquivo |
|---|---|---|---|---|---|
| RF-001 | Entrar no app com matrícula institucional | Must | Proposto | Usuário / Marco I, Portaria (ENT-002) | [RF-001.md](requisitos/RF-001.md) |
| RF-002 | Identificar categoria de acesso e valor | Must | Proposto | Sistema / Portaria UFPB nº 278/2025 (ENT-002) | [RF-002.md](requisitos/RF-002.md) |
| RF-003 | Comprar e pagar o ticket | Must | Proposto | Usuário / Entrevistas (ENT-001) | [RF-003.md](requisitos/RF-003.md) |
| RF-004 | Gerar QR Code e código de validação | Must | Proposto | Sistema / Marco I | [RF-004.md](requisitos/RF-004.md) |
| RF-005 | Validar o ticket na entrada | Must | Proposto | Fiscal / Marco I | [RF-005.md](requisitos/RF-005.md) |
| RF-006 | Recusar código utilizado ou de outra data | Must | Proposto | Sistema / Brainstorming (ENT-003) | [RF-006.md](requisitos/RF-006.md) |
| RF-007 | Consultar o cardápio do dia | Could | Proposto | Usuário / Marco I | [RF-007.md](requisitos/RF-007.md) |
| RF-008 | Avisar mudança no cardápio | Could | Proposto | Sistema / Marco I | [RF-008.md](requisitos/RF-008.md) |
| RF-009 | Notificar momento de pagar ou validar | Could | Proposto | Sistema / Funcionária do RU (ENT-001) | [RF-009.md](requisitos/RF-009.md) |
| RF-010 | Atualizar o cardápio | Could | Proposto | Funcionário / Marco I | [RF-010.md](requisitos/RF-010.md) |
| RF-011 | Gerar relatório de uso | Should | Proposto | Funcionário / Marco I | [RF-011.md](requisitos/RF-011.md) |
| RF-012 | Disponibilizar ticket diário da Categoria I | Must | Proposto | Sistema / Equipe (a confirmar com PRAPE/SRU) | [RF-012.md](requisitos/RF-012.md) |
| RF-013 | Liberar entrada por matrícula digitada | Must | Proposto | Fiscal / Marco I | [RF-013.md](requisitos/RF-013.md) |
| RF-014 | Cadastrar perfil de dependente | Could | Proposto | Usuário / Equipe | [RF-014.md](requisitos/RF-014.md) |
| RF-015 | Agendar autorização de pagamento | Could | Proposto | Usuário / Entrevistas (ENT-001) | [RF-015.md](requisitos/RF-015.md) |
| RF-016 | Reportar um problema | Could | Proposto | Usuário / Equipe | [RF-016.md](requisitos/RF-016.md) |
| RF-017 | Ver localização e horários do RU | Could | Proposto | Usuário / Equipe | [RF-017.md](requisitos/RF-017.md) |

## Não funcionais
| ID | Atributo de qualidade | Critério verificável | Prioridade | Arquivo |
|---|---|---|---|---|
| RNF-001 | Desempenho | A validação de um código na entrada deve levar no máximo 4 segundos em 90% das tentativas, com 4G ou Wi-Fi do RU. | Must | [RNF-001.md](requisitos/RNF-001.md) |
| RNF-002 | Segurança | Cada ticket deve ser de uso único, vinculado a um usuário, à data de sua emissão (dia do consumo, conforme RN-001) e a uma refeição específica (café da manhã, almoço ou jantar — DEC-011), expirando às 23h59 dessa mesma data. Consumir outra refeição exige um novo ticket. O QR Code e o código de validação do mesmo ticket contam como um único uso, e o código de validação deve ser único entre os tickets válidos do dia. | Must | [RNF-002.md](requisitos/RNF-002.md) |
| RNF-003 | Contingência | Quando o usuário estiver sem internet na entrada, a validação ocorre normalmente a partir do ticket exibido offline no app (RNF-010). Quando a internet ou o serviço do RU falharem, o modo de contingência por matrícula digitada (RF-013) deve ficar disponível ao fiscal em até 1 minuto, sem reiniciar o sistema, utilizando cache local criptografado (com os tickets válidos do dia e miniaturas comprimidas das fotos de perfil) e sincronizando os registros quando a conexão retornar. | Must | [RNF-003.md](requisitos/RNF-003.md) |
| RNF-004 | Privacidade | O app não deve armazenar dados de cartão, conta bancária ou pagador de Pix; guarda apenas matrícula, categoria, identificador da transação de cobrança, estado dos tickets, a miniatura da foto do perfil obtida do cadastro institucional, os registros de validação, os dados de dependentes cadastrados com consentimento do responsável e os relatos de problema, protocolos e anexos fotográficos enviados voluntariamente no suporte (RF-016), mantidos pelo prazo necessário ao atendimento (LGPD, DEC-014). | Must | [RNF-004.md](requisitos/RNF-004.md) |
| RNF-005 | Disponibilidade | O app deve ter disponibilidade de pelo menos 99% durante o funcionamento do RU, incluindo o pico. | Must | [RNF-005.md](requisitos/RNF-005.md) |
| RNF-006 | Usabilidade | Um usuário novo deve conseguir comprar o ticket em até 7 toques depois do login, sem treinamento. | Should | [RNF-006.md](requisitos/RNF-006.md) |
| RNF-007 | Compatibilidade | O app deve funcionar em Android 10 ou superior e iOS 15 ou superior. | Should | [RNF-007.md](requisitos/RNF-007.md) |
| RNF-008 | Acessibilidade | O app deve seguir os critérios de contraste e de área de toque do WCAG 2.1, nível AA. | Should | [RNF-008.md](requisitos/RNF-008.md) |
| RNF-009 | Auditoria | O sistema deve registrar data, hora, fiscal e forma de validação de cada entrada, pelo prazo que a instituição definir. | Should | [RNF-009.md](requisitos/RNF-009.md) |
| RNF-010 | Disponibilidade | Depois de emitidos, o QR Code e o código de validação do dia devem continuar visíveis no app sem conexão com a internet. | Must | [RNF-010.md](requisitos/RNF-010.md) |

Os valores numéricos dos RNF são propostas da equipe e ainda precisam ser confirmados com o RU.

## Critério de priorização
Escala MoSCoW (Must, Should, Could, Won't). A prioridade foi definida pela equipe a partir das causas das filas e ainda precisa ser confirmada com o RU. Um requisito é aceito somente se for específico, mensurável e verificável.

Ajustes após a validação (VAL-002) e revisão de consistência: a compra do ticket (RF-003) foi confirmada como principal e continua Must; RF-009 passou de Should para Could (menor média, 4,21; 1% o escolheria como função única); RF-011 passou de Won't para Should por decisão da equipe (DEC-007); RNF-009 passou de Could para Should porque o relatório de uso (RF-011, Should) e a validação dependem dos registros de entrada (INC-010, DEC-012).

Justificativa dos demais requisitos Must:

- **RF-001** (entrar com a matrícula): é pré-requisito de todos os fluxos. Sem identificar o usuário, não há como aplicar a categoria (RN-002) nem vincular o ticket a uma pessoa (RNF-002).
- **RF-002** (categoria e valor): o valor cobrado depende da categoria definida pela Portaria UFPB nº 278/2025 (RN-002). Sem ele, a compra (RF-003) não pode ser feita.
- **RF-004** (QR Code e código de validação): substitui a digitação da matrícula na catraca, etapa apontada como a mais demorada por 35% dos respondentes (VAL-002).
- **RF-005** (validar o ticket na entrada): sem a validação, o ticket comprado no app não dá acesso ao RU. Atua sobre a catraca, a etapa mais citada (VAL-002).
- **RF-006** (recusar código utilizado ou de outra data): garante o uso único do ticket (RN-001, RNF-002). Sem ele, um mesmo código poderia liberar várias entradas.
- **RF-012** (ticket diário da Categoria I): esses usuários não pagam e não passam pelo caixa, então só entram pelo app se o ticket for disponibilizado. Entre os 28 respondentes com subsídio total, 18 apontaram a catraca como a etapa de maior perda de tempo (VAL-002).
- **RF-013** (liberar por matrícula digitada): é a contingência quando o app ou a internet falham. Sem ela, a entrada pararia; 49% dos usuários nem sempre têm internet na entrada (VAL-002).
- **RNF-001** (validação em até 4 s): a catraca é hoje a etapa mais lenta (35%, VAL-002). Se a validação for lenta, o app não reduz a fila.
- **RNF-002** (uso único e expiração): aplica a RN-001 e impede o reuso ou o compartilhamento do código.
- **RNF-003** (contingência em até 1 minuto): com 49% dos usuários sem internet garantida na entrada (VAL-002), uma falha no pico sem contingência rápida pararia a entrada.
- **RNF-004** (privacidade): exigência da LGPD e da RN-003. O RUMA não pode reter dados de pagamento.
- **RNF-005** (disponibilidade de 99%): a compra pelo app é a função principal (73% a escolheriam como função única, VAL-002). Com o app fora do ar no pico, a fila volta para o caixa.
- **RNF-010** (ticket visível sem internet): 49% dos usuários nem sempre têm internet na entrada (VAL-002). Sem isso, o usuário não consegue apresentar o código.

## Checklist de qualidade
- [x] Cada requisito possui ID único, origem, prioridade e status
- [x] Cada RF descreve comportamento observável do sistema
- [x] Cada RNF apresenta condição e medida de verificação
- [x] Regras de negócio não estão confundidas com RF/RNF
- [x] Conflitos, dependências e exceções estão explícitos
- [x] Requisitos críticos possuem justificativa de prioridade
