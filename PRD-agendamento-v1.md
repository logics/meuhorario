# [NOME] — Documento de requisitos do produto (PRD) v1.1

| Campo | Valor |
|---|---|
| Produto | [NOME] (nome ainda não definido) |
| Empresa | Logics Software |
| Versão | 1.1 |
| Data | 03/12/2026 (America/Sao_Paulo) |
| Status | Pronto para virar especificação técnica |
| Piloto | Rony (barbearia, cliente fundador) |
| Uso | Base para especificar a v1. Descreve *o que* o produto precisa fazer, não *como* construí-lo. Não define linguagem, framework, banco nem hospedagem. |

O nome comercial ainda está em discussão. **[NOME]** é o placeholder em todo o texto.

### Histórico

| Versão | Data | O que mudou |
|---|---|---|
| 1.1 | 03/12/2026 | Incorpora as decisões do Romeu: OpenWA na v1, com migração posterior à API oficial da Meta; catálogo básico padrão; prazo de cancelamento de 1 hora; dois lembretes; confirmação de presença; padrões num único lugar de configuração; demais regras fechadas na seção 13. |
| 1.0 | 03/12/2026 | Primeira versão do PRD, sem stack, para as conversas de especificação. |

---

## 1. Visão

[NOME] é o sistema de agendamento da Logics Software para barbearias e, desde a v1, para outros negócios que vendem horário: salões, estética e clínicas. A casa divulga um link e um QR code. O cliente escolhe serviço, profissional e horário no celular, sem instalar aplicativo e sem criar senha. O dono e os profissionais acompanham a agenda do dia, também pelo celular. Confirmação e lembretes chegam por mensagem, com reserva se o envio principal falhar.

A Logics é dona do produto. O Rony é o primeiro cliente de verdade: a v1 precisa servir à operação dele e a outras casas, sem retrabalho de núcleo. Personalização de uma única casa, se existir, fica fora do núcleo e é tratada à parte.

---

## 2. Problema

Hoje a agenda do piloto — e a de muitas casas semelhantes — vive no WhatsApp. Isso gera quatro dores:

1. **Conflito de horário.** Duas conversas paralelas marcam o mesmo profissional no mesmo intervalo.
2. **Esquecimento.** O cliente marca e não recebe um lembrete claro, no momento certo, com os dados do compromisso.
3. **Falta (no-show).** O horário fica vazio e ninguém o reaproveita a tempo.
4. **Tempo perdido.** A casa gasta o expediente respondendo mensagem para marcar, remarcar e cancelar.

O cliente quer marcar sozinho, a qualquer hora — inclusive com a casa fechada — e alterar ou cancelar sem esperar resposta, enquanto ainda couber na regra da casa.

---

## 3. Públicos

| Público | Papel na v1 |
|---|---|
| **Cliente final** | Marca, confere, confirma presença, remarca e cancela pelo link, sem senha. Recebe confirmação e dois lembretes. |
| **Dono do estabelecimento** | Configura a casa, vê a agenda de todos, marca horários de balcão ou telefone, registra atendimento ou falta, bloqueia intervalos e divulga o link/QR. |
| **Profissional** | Entra com login próprio, vê só a agenda dele, registra atendimento ou falta, e pode bloquear intervalos e encaixar horários **somente na própria agenda**. |
| **Operação Logics** | Cadastra a casa, associa o plano, ativa ou suspende o acesso e presta suporte. Só entra no painel da casa com autorização do dono; cada acesso fica registrado. |

A v1 não é um marketplace e não leva o cadastro do cliente de uma casa para outra. Os dados de cada estabelecimento permanecem isolados (RNF-01 e RN-12).

---

## 4. Premissas da v1

1. Um estabelecimento, vários profissionais e serviços. O produto já nasce pronto para **muitos estabelecimentos**; cada casa opera sem enxergar a dos outros.
2. O núcleo serve a barbearia, salão, estética e clínica. A interface usa termos genéricos (serviço, profissional, horário, cliente).
3. Mobile-first para cliente, dono e profissional. No computador, as mesmas telas se ampliam (a agenda do dia pode passar de abas para colunas).
4. Preço de serviço na v1 é **valor fixo**, visível antes de qualquer dado pessoal. Faixas “a partir de” ficam de fora.
5. Confirmação, lembretes e avisos de alteração saem de **um número único da Logics**. O custo entra na mensalidade. Número próprio de cada casa fica para a fase 2.
6. Mensagens de marketing, promoção ou reativação **não entram** na v1. Só há mensagem transacional ligada a um agendamento, e só para o cliente que marcou.
7. A v1 **começa no OpenWA**, já instalado e em funcionamento em https://wa.logics.com.br/, e **migra depois para a API oficial da Meta**. O canal de notificação fica atrás de uma interface de provedor, para essa troca não redesenhar o produto. Há reserva por e-mail. O OpenWA é caminho não oficial e traz risco de restrição ou banimento do número; a v1 mitiga com mensagens só transacionais, ritmo de envio e a reserva por e-mail.
8. Não há levantamento específico da casa do piloto. Toda casa nova entra com um **catálogo básico padrão** de serviços comuns a barbearia e salão; o dono cadastra, edita ou remove tudo no painel.
9. Todos os valores padrão (prazos, lembretes, intervalos, catálogo básico, textos de mensagem etc.) ficam num **único lugar de configuração**, fáceis de mudar depois, nunca espalhados pelo código (RNF-12 e seção 9.1).

---

## 5. Modelo comercial que o produto deve suportar

O plano da casa é definido pelo **número de profissionais ativos**.

| Faixa | Mensalidade | Setup (uma vez) |
|---|---|---|
| 1 a 2 profissionais | R$ 99/mês | R$ 690 |
| 3 a 5 profissionais | R$ 139/mês | R$ 990 |
| 6 a 10 profissionais | R$ 179/mês | R$ 1.490 |
| 11 ou mais | Sob consulta | Sob consulta |

O setup cheio fica **isento** no plano com fidelidade de 12 meses. O produto registra o plano, a data de início, se há fidelidade de 12 meses e se o setup foi isento ou cobrado; recusa profissionais ativos além da faixa (RN-13); e permite upgrade ou downgrade sem perder o histórico.

O sistema associa um plano à casa como a qualquer cliente. Condições comerciais específicas do piloto (desconto, contraprestações) estão **adiadas** e ficam fora deste PRD até haver página de vendas. O setup, quando houver, é a configuração inicial pelo painel (serviços, profissionais, jornadas, preços, link e QR), sem intervenção técnica no núcleo.

---

## 6. Jornadas

1. **Cliente marca pelo link.** Abre o link ou o QR no celular, sem instalar nada e sem senha. Vê serviços com duração e preço **antes** de se identificar. Escolhe serviço, profissional (ou “sem preferência”), dia e horário — o calendário destaca os dias com vaga e oferece o “próximo horário livre”. Até o horário, no máximo três toques, sem pop-up de venda. Informa nome, celular, e-mail se quiser, aceita as mensagens transacionais e a política de privacidade, confere o resumo e confirma. Vê uma tela com os dados do horário, endereço, política de cancelamento e ações para adicionar à agenda do aparelho, remarcar e cancelar.
2. **Cliente remarca ou cancela.** Pela tela de confirmação ou pelo link da mensagem, até 1 hora antes do início (ou outro prazo que o dono tenha configurado). Fora do prazo, o sistema explica a regra e pede que a alteração passe pela casa. A vaga liberada volta a ficar disponível.
3. **Cliente recebe confirmação, lembretes e confirma presença.** Ao marcar, recebe o resumo e o link de gestão. Recebe dois lembretes (padrão: 24 horas e 2 horas antes), cada um com o resumo, o link e a ação **“confirmo que venho”**. Ao confirmar, o agendamento passa a um status próprio. Se a mensagem principal falhar e houver e-mail, o e-mail entra como reserva. Se os dois falharem, o painel sinaliza a falha.
4. **Dono (ou a Logics no setup) deixa a casa pronta.** A casa já nasce com o catálogo básico. O dono ajusta dados da casa, serviços, profissionais, quem executa cada serviço, jornadas, bloqueios, prazo de cancelamento, antecedência dos dois lembretes e intervalo entre atendimentos. Copia o link e o QR para divulgar.
5. **Dono opera o dia.** Vê a agenda por profissional e a visão “todos”. Marca horário de balcão ou telefone, bloqueia intervalo, registra atendido ou faltou, e remarca ou cancela em nome do cliente — inclusive fora do prazo.
6. **Profissional opera a própria agenda.** Entra com login próprio, vê só os horários dele, registra atendido ou faltou, bloqueia intervalos e encaixa horários — somente na própria agenda. Não configura a casa nem vê a agenda dos colegas.
7. **Operação Logics habilita uma casa.** Cria o estabelecimento, associa o plano, define o dono inicial e ativa a casa. Pode suspender o acesso sem apagar o histórico enquanto a retenção estiver vigente. Para ver a agenda operacional, pede autorização do dono; o acesso fica registrado.
8. **Fim de contrato.** Depois do encerramento, o dono pode exportar os dados da casa por 30 dias. Aos 90 dias, os dados são apagados, mantendo só o que a lei exigir.

---

## 7. Requisitos funcionais

**Estabelecimento, plano e acessos**

- **FR-01.** Criar, editar, ativar e suspender um estabelecimento, com nome público, endereço, contato visível ao cliente, logotipo opcional e fuso horário guardado por casa (na v1 o valor é sempre America/Sao_Paulo).
- **FR-02.** Associar à casa um plano por faixa de profissionais (1–2, 3–5, 6–10 ou sob consulta), com ou sem fidelidade de 12 meses, e registrar se o setup foi isento ou cobrado.
- **FR-03.** O dono autentica-se e gerencia a casa. Cada profissional autentica-se com login próprio, restrito à própria agenda: ver horários, registrar atendido ou faltou, bloquear intervalos e encaixar agendamentos. Há recuperação de senha para os dois papéis.
- **FR-04.** A operação Logics cadastra casas, planos e o dono inicial num acesso próprio. Só acessa o painel operacional da casa com autorização do dono, e cada acesso fica registrado (quem, quando, o que).

**Serviços e profissionais**

- **FR-05.** Cadastrar serviços com nome, categoria opcional, duração, preço fixo, intervalo após o atendimento (em minutos, padrão zero), se está ativo e quais profissionais os executam. Uma combinação de procedimentos é mais um serviço, com duração, preço e intervalo próprios.
- **FR-06.** Toda casa nova já entra com um catálogo básico padrão de serviços comuns a barbearia e salão (definido no ponto único de configuração). O dono cadastra, edita ou remove qualquer serviço no painel.
- **FR-07.** Cadastrar profissionais com nome, se está ativo, jornada semanal, intervalos, folgas recorrentes e foto opcional. A ordem de cadastro é a ordem usada no “sem preferência” (FR-10).
- **FR-08.** Criar e remover bloqueios pontuais na agenda de um profissional (data, início, fim e motivo interno opcional). O dono bloqueia qualquer profissional da casa; o profissional, só a própria agenda. Horário bloqueado não aparece como vaga.

**Agenda e disponibilidade**

- **FR-09.** Calcular os horários livres a partir da jornada, intervalos, folgas, bloqueios, agendamentos já confirmados, da duração do serviço e do intervalo configurado nesse serviço. Não há sobreposição na agenda de um mesmo profissional.
- **FR-10.** Oferecer “sem preferência”: o sistema atribui o **primeiro profissional livre na ordem do cadastro** que esteja apto ao serviço e disponível no horário escolhido. Se ninguém estiver livre naquele horário, oferece o próximo horário livre segundo o mesmo critério.
- **FR-11.** Destacar no calendário do cliente os dias com vaga para a combinação serviço + profissional (ou “sem preferência”) e indicar o próximo horário livre.
- **FR-12.** Impedir dois agendamentos do mesmo profissional em intervalos que se cruzam (incluindo o intervalo após o atendimento), inclusive quando duas pessoas tentam o mesmo horário ao mesmo tempo. Quem não ficar com a vaga vê uma mensagem clara e escolhe outro horário.

**Agendamento pelo cliente (link público)**

- **FR-13.** Cada casa tem um link estável e um QR code equivalentes, que abrem a jornada do cliente no navegador do celular, sem instalação e sem senha.
- **FR-14.** A lista de serviços ativos, com duração e preço, aparece antes de qualquer identificação. Até a escolha do horário, no máximo três toques, sem pop-up de venda ou cadastro antecipado.
- **FR-15.** Para confirmar, o cliente informa nome, celular e, se quiser, e-mail; aceita receber as mensagens transacionais e a política de privacidade (o aceite aparece no próprio link de agendamento); e vê o resumo (serviço, profissional, data, hora, duração, valor) antes de fechar. O texto final do aceite depende do [NOME] (seção 13).
- **FR-16.** Depois da confirmação, uma tela própria mostra esses dados, o endereço da casa, a política de cancelamento e ações para adicionar o compromisso à agenda do aparelho, remarcar e cancelar.
- **FR-17.** O cliente volta a essa gestão por um link único do agendamento, exibido na tela e enviado nas mensagens, ainda sem senha. Nesse link também confirma presença, remarca e cancela. O link não revela horários de outras pessoas. A página pública também não exibe nome nem contato de outros clientes.

**Remarcação, cancelamento, presença e status**

- **FR-18.** O dono configura no painel o prazo, em horas ou minutos antes do início, até o qual o cliente pode cancelar ou remarcar sozinho, e o texto da política exibido ao cliente. O padrão é 1 hora (seção 9.1).
- **FR-19.** Dentro do prazo, o cliente cancela ou remarca pelo link. A remarcação escolhe um novo horário livre e libera o anterior. Fora do prazo, o sistema recusa a ação do cliente e explica a regra.
- **FR-20.** O dono cancela ou remarca em nome do cliente a qualquer momento, inclusive fora do prazo. O profissional pode encaixar e remarcar apenas horários da própria agenda, dentro das mesmas regras de vaga.
- **FR-21.** Cada agendamento tem um status visível no painel: **agendado**, **presença confirmada**, **atendido**, **faltou** ou **cancelado**. O dono e o profissional do horário marcam atendido ou faltou. Cancelamento não se confunde com falta. A confirmação de presença é uma ação do cliente e não substitui o registro de atendimento.
- **FR-22.** Nos lembretes (e no link de gestão), o cliente tem a ação **“confirmo que venho”**. Ao usá-la, o status passa a **presença confirmada**. Confirmar uma vez basta; um segundo lembrete já não pede de novo. Não confirmar não cancela o horário: o status permanece **agendado**.

**Painel do dono e do profissional**

- **FR-23.** Agenda do dia, pensada para o celular, com navegação por profissional e uma visão “todos” para o dono. No computador, a visão “todos” pode aparecer em colunas.
- **FR-24.** O dono cria agendamento de balcão ou telefone (os mesmos dados do cliente, preenchidos por ele, com o aceite registrado), cria bloqueios em qualquer agenda da casa e copia o link e o QR.
- **FR-25.** O profissional vê apenas a própria agenda, registra atendido ou faltou, bloqueia intervalos e encaixa horários somente nela.
- **FR-26.** Dono e profissionais navegam para outros dias e abrem o detalhe de um horário (cliente, serviço, valor, status, confirmação de presença e remarcações daquele compromisso).

**Notificações**

- **FR-27.** Ao confirmar um agendamento (pelo link ou pelo painel), o sistema envia ao cliente uma confirmação com resumo e o link de gestão. No link público, o envio depende do aceite (FR-15). No painel, o dono registra o aceite com o cliente presente ou ao telefone.
- **FR-28.** Cada casa tem **dois lembretes**, com antecedência configurável no painel. O padrão é 24 horas e 2 horas antes do início. No momento configurado, se o horário ainda estiver válido, o sistema envia o lembrete com resumo, link de gestão e a ação “confirmo que venho”.
- **FR-29.** As mensagens da v1 são só transacionais e ligadas a um agendamento: confirmação, lembretes, aviso de remarcação ou cancelamento, e o pedido de confirmação de presença. Não há disparo de marketing, promoção ou reativação. Só recebe mensagem o cliente daquele horário.
- **FR-30.** Na v1, as mensagens saem de um número único da Logics — não de um número da casa e não de um celular pessoal. O texto **começa com o nome da casa**, para o cliente reconhecer o remetente. O aceite e a mensagem deixam claro que se trata do horário marcado naquela casa, via [NOME].
- **FR-31.** O envio passa por uma **interface de provedor**: na v1 o provedor é o OpenWA (https://wa.logics.com.br/); a troca posterior para a API oficial da Meta não deve exigir redesenhar o restante do produto. Há ritmo de envio, configurado pela Logics, para reduzir o risco de restrição do número.
- **FR-32.** Para cada envio, o sistema registra destino, tipo, data e hora da tentativa e o status (enviada, entregue, falhou, ou o equivalente que o canal informar).
- **FR-33.** Se a mensagem principal falhar e o cliente tiver e-mail, o sistema envia a mesma informação por e-mail e registra o envio. Se não houver e-mail ou se o e-mail também falhar, o painel sinaliza a falha para a casa tratar manualmente.
- **FR-34.** Remarcação, cancelamento e confirmação de presença geram o aviso correspondente ao cliente, com as mesmas regras de aceite, registro e reserva.
- **FR-35.** Não há teto fixo de mensagens por casa. Há alerta à Logics quando o volume de uma casa (ou do número único) sair do padrão — por exemplo, um lembrete mal configurado disparando em lote.

**Cadastro mínimo, exportação e retenção**

- **FR-36.** A partir dos agendamentos, a casa reúne um cadastro mínimo (nome, celular, e-mail se houver) para buscar e pré-preencher um horário de balcão, sem conta nem senha do cliente. O dono pode corrigir esses dados. Não há, na v1, histórico do cliente entre estabelecimentos nem login social (fase 2).
- **FR-37.** Após o fim do contrato, o dono pode exportar os dados da casa por **30 dias**. Aos **90 dias**, os dados são apagados, mantendo só o que a lei exigir. O dono também atende, enquanto a casa estiver ativa, pedidos do titular de acesso, correção e exclusão (RNF-09).

---

## 8. Regras de negócio

- **RN-01.** Um profissional não tem dois compromissos (agendamento ou bloqueio) com intervalos sobrepostos. A duração ocupada é a do serviço **mais** o intervalo configurado naquele serviço (padrão zero).
- **RN-02.** Só entra na grade do cliente um horário que caiba inteiro na jornada do profissional, fora de intervalos, folgas e bloqueios, incluindo o intervalo após o atendimento, e que ainda esteja livre no instante da confirmação.
- **RN-03.** Só profissionais **ativos** e aptos àquele serviço aparecem no link público. Profissional inativo some do link, mas os horários já marcados permanecem no painel até serem cumpridos, remarcados ou cancelados.
- **RN-04.** Serviço inativo some do link público e não aceita nova marcação. Horários já marcados com esse serviço seguem no painel.
- **RN-05.** O cliente só cancela ou remarca até o prazo configurado pelo dono. O padrão é **1 hora antes do início**, alterável no painel.
- **RN-06.** Passado esse prazo, só o dono altera o horário (o profissional não cancela nem remarca fora da própria agenda, e nunca fora do prazo em nome do cliente além do encaixe na agenda dele). Falta não é cancelamento e não libera a vaga depois de o horário ter começado.
- **RN-07.** Cancelamento antes do início libera a vaga imediatamente.
- **RN-08.** A marcação pelo link já nasce com status **agendado**. A ação “confirmo que venho” muda o status para **presença confirmada**. Não confirmar não cancela o horário.
- **RN-09.** Preço e duração exibidos na confirmação são os do momento da marcação e ficam registrados no agendamento, mesmo que o serviço mude depois.
- **RN-10.** Um agendamento da v1 contém um serviço e um profissional. Vários procedimentos no mesmo compromisso se resolvem cadastrando um serviço combinado (FR-05).
- **RN-11.** Horários no passado não são oferecidos ao cliente. Remarcação só para horário futuro e livre.
- **RN-12.** Isolamento: usuários, clientes, serviços, agendas, mensagens e qualquer visão de um estabelecimento não são visíveis nem alteráveis por outro. O link de gestão abre só aquele compromisso. O suporte da Logics só acessa o painel da casa com **autorização do dono**, e cada acesso fica registrado.
- **RN-13.** O número de profissionais **ativos** não pode ultrapassar a faixa do plano. A ativação além do limite é recusada, com indicação de upgrade. Profissionais inativos não contam no limite.
- **RN-14.** Sem o aceite das mensagens transacionais e da política de privacidade, a marcação pelo link não se completa. No painel, confirmação e lembretes só saem com o aceite registrado.
- **RN-15.** Na v1 não se enviam mensagens de marketing, mesmo que o cliente tenha aceitado as mensagens transacionais. Só há envio ligado a um agendamento existente, para o cliente daquele horário, com ritmo de envio.
- **RN-16.** O fuso de cada estabelecimento fica **guardado no cadastro da casa**. Na v1, o valor em uso é sempre America/Sao_Paulo; a interface não oferece outro fuso nesta versão.
- **RN-17.** O link de marcação permanece disponível com a casa fechada; apenas não oferece horários fora da jornada cadastrada.
- **RN-18.** No “sem preferência”, vence o primeiro profissional livre na **ordem do cadastro**, apto ao serviço.
- **RN-19.** Após o fim do contrato, a exportação pelo dono fica disponível por 30 dias. Aos 90 dias os dados da casa são apagados, salvo o que a lei exigir que seja mantido.

---

## 9. Requisitos não funcionais (em resultado)

Estes itens descrevem o resultado a alcançar, não a forma de implementar.

- **RNF-01. Isolamento.** Pelo uso normal ou por manipulação de link, uma casa não lê nem altera dados de outra. Uma falha aqui é defeito grave.
- **RNF-02. Mobile-first.** Cliente, dono e profissional cumprem as jornadas da seção 6 numa só mão, em tela de celular, com texto legível, contraste alto e botões grandes. O computador é complemento, não a tela principal.
- **RNF-03. Sem fricção para o cliente.** A marcação completa-se no navegador do celular, sem instalar aplicativo, sem senha e sem cadastro prévio. Uma pessoa leiga conclui a jornada sem treinamento.
- **RNF-04. Disponibilidade do link.** O cliente marca fora do horário comercial da casa. Indisponibilidade prolongada do link público noites e fins de semana é falha do produto.
- **RNF-05. Consistência da vaga.** Sob uso simultâneo, o sistema nunca confirma dois agendamentos sobrepostos para o mesmo profissional. Quem perder a vaga é informado na hora.
- **RNF-06. Rapidez percebida.** Em conexão móvel comum, a jornada do cliente e a agenda do dia respondem sem parecer que travaram. Números-alvo de tempo ficam para a especificação.
- **RNF-07. Entrega das notificações.** Confirmação e lembretes são tentados de forma confiável; cada tentativa fica registrada com status; há reserva por e-mail; e a casa vê quando a entrega falhou.
- **RNF-08. Segurança dos acessos.** Só o dono e os profissionais da casa, com credencial válida, entram no painel. O suporte da Logics só entra com autorização do dono, e o acesso é registrado. O link público e o link de gestão não expõem dados de outras pessoas e não permitem ações além das previstas.
- **RNF-09. Dados pessoais.** Coleta-se só o necessário para marcar e avisar (nome, celular, e-mail opcional, aceites e o histórico daquele compromisso). O dono atende pedidos do titular de acesso, correção e exclusão. Após o fim do contrato, vale a RN-19 (exportação em 30 dias, exclusão em 90, salvo obrigação legal).
- **RNF-10. Idioma.** Toda a interface da v1 está em português do Brasil, em linguagem direta, adequada a salão, barbearia, estética e clínica.
- **RNF-11. Visibilidade operacional.** A Logics percebe envios de notificação falhando em lote, volume anômalo numa casa ou no número único, e uma casa que não consegue entrar no painel, sem precisar inspecionar a agenda dos clientes para isso.
- **RNF-12. Configuração central dos padrões.** Todos os valores padrão (prazos, lembretes, intervalos, catálogo básico, textos de mensagem, ritmo de envio, limiar de volume anômalo etc.) ficam num **único lugar de configuração**, fáceis de alterar depois, e **nunca espalhados pelo código**. Os que o dono pode mudar aparecem no painel administrativo. Trocar um padrão não exige caçar valores soltos na implementação.
- **RNF-13. Canal trocável.** A migração do OpenWA para a API oficial da Meta não redesenha o produto: o restante do sistema fala com uma interface de provedor, não com um provedor específico.

### 9.1 Padrões configuráveis

| Padrão | Valor inicial | Quem pode alterar |
|---|---|---|
| Prazo de cancelamento e remarcação pelo cliente | 1 hora antes do início | Dono, no painel |
| Lembrete 1 | 24 horas antes do início | Dono, no painel |
| Lembrete 2 | 2 horas antes do início | Dono, no painel |
| Intervalo após o atendimento | 0 minutos, configurável por serviço | Dono, no painel (por serviço) |
| Catálogo básico de serviços da casa nova | conjunto padrão de serviços comuns a barbearia e salão (a especificação lista os itens) | Logics define o padrão do produto; o dono cadastra, edita ou remove na casa |
| Textos das mensagens transacionais | modelos que começam com o nome da casa | Logics altera o modelo; o nome visível é o da casa |
| Texto do aceite de mensagens e da política de privacidade | texto padrão no link de agendamento (redação final depende do [NOME]) | Logics |
| Fuso horário da casa | America/Sao_Paulo, já guardado no cadastro | Logics na v1 (a casa ainda não troca o fuso nesta versão) |
| Ritmo de envio das mensagens | definido pela Logics no ponto único de configuração | Logics |
| Limiar de volume anômalo para alerta | definido pela Logics no ponto único de configuração | Logics |
| Política de cancelamento exibida ao cliente | texto alinhado ao prazo padrão de 1 hora | Dono, no painel |

---

## 10. Fora do escopo da v1

Não entram nesta versão (parte reaparece na fase 2):

- clube ou plano de assinatura do cliente da casa (mensalidade de cortes, regra de dias, cobrança recorrente);
- sinal, pagamento antecipado, Pix, link de cobrança ou qualquer meio de pagamento;
- comissão por profissional, caixa, estoque, comanda ou nota fiscal;
- relatórios de faturamento, ocupação, faltas e serviços mais procurados, além da visão operacional do dia;
- lista de espera e preenchimento automático da vaga quando alguém cancela;
- login do cliente (Google, Apple ou senha) e histórico do cliente entre unidades;
- preferências avançadas, fidelidade, cupons e campanhas;
- número de WhatsApp próprio de cada estabelecimento;
- mensagens de marketing, robô de conversa ou atendimento comercial automatizado;
- integração com agenda externa além de o cliente adicionar o compromisso pontual ao aparelho;
- várias unidades sob o mesmo login de dono (redes); cada casa é um estabelecimento;
- aplicativo nativo nas lojas, totem no balcão ou vitrine “casas perto de mim”;
- prontuário, convênio, fila clínica ou recurso regulado de saúde — clínica entra na v1 só no recorte de agendar serviços e horários, igual ao salão;
- página de vendas e condições comerciais específicas do piloto (adiado);
- troca de fuso pela casa (o campo já existe; a escolha de outro fuso fica para depois).

A migração do OpenWA para a API oficial da Meta é prevista após o início da v1 e não é item de fase 2 de produto: é troca de provedor atrás da mesma interface (FR-31 e RNF-13).

---

## 11. Fase 2

Começa depois da v1 em uso no piloto e de uma decisão expressa de prioridade. Itens já levantados, em ordem informal:

1. **Clube de assinatura** (plano mensal do cliente da casa), com controle de vagas e regra de dias.
2. **Sinal ou pagamento por Pix** para reduzir faltas.
3. **Relatórios:** faturamento previsto, taxa de faltas, ocupação e serviços mais procurados.
4. **Comissão** por profissional.
5. **Lista de espera** e oferecimento automático da vaga liberada por um cancelamento.
6. **Login opcional do cliente** (Google e/ou Apple), para ver o histórico de serviços em cada casa. Quem não quiser continua marcando sem senha, como na v1. O histórico se liga pelo celular ou pelo e-mail já usados nos agendamentos.
7. **Preferências do cliente, fidelidade e cupons.**
8. **Número de WhatsApp próprio** de cada estabelecimento (opcional).
9. **Integração com Google Agenda**, operação de várias unidades no mesmo grupo e aplicativo nativo — somente se houver demanda comprovada.

---

## 12. Métricas de sucesso

A v1 será bem-sucedida no piloto quando, após um período curto de uso real (sugerido: 30 dias com a casa no ar, a ajustar com o Rony):

1. **Uso diário.** A agenda do expediente é operada no [NOME] (marcação, atendimento e falta), e não só numa planilha ou conversa paralela.
2. **Adoção do link.** Meta inicial a validar com o piloto: pelo menos 50% dos horários novos no período vêm do link do cliente, e não só do balcão.
3. **Zero conflito confirmado.** Nenhum caso de dois clientes com horário sobreposto no mesmo profissional por falha do sistema.
4. **Confirmação e lembretes chegam.** Pelo menos 95% das confirmações e dos lembretes de horários válidos são entregues pelo canal principal ou, quando este falha, pela reserva em e-mail — ou a falha aparece no painel a tempo de a casa avisar o cliente.
5. **Autoatendimento.** O cliente remarca, cancela ou confirma presença sozinho pelo link, dentro das regras, e a vaga de um cancelamento reaparece para outras marcações.
6. **Operação no celular.** O dono conclui o dia no celular (ver a agenda, encaixar um horário, bloquear um intervalo, marcar falta ou atendimento) sem precisar de um computador.
7. **Feedback do piloto** (sugerido: quinzenal no primeiro trimestre) não aponta bloqueio que impeça o uso diário. Melhorias alimentam a fase 2 ou um ajuste da v1, conforme a gravidade.

Métricas comerciais (casas assinantes, churn, payback) são da operação da Logics e não medem, sozinhas, se a v1 funciona.

---

## 13. Decisões e pendências

### Decisões tomadas em 03/12/2026

| # | Tema | Decisão |
|---|---|---|
| 1 | Nome comercial | Continua em aberto; o placeholder é [NOME]. |
| 2 | Canal de WhatsApp | A v1 começa no OpenWA (já em https://wa.logics.com.br/) e migra depois para a API oficial da Meta; o canal fica atrás de uma interface de provedor, com e-mail como reserva, ritmo de envio e só mensagens transacionais, em razão do risco de restrição do número. |
| 3 | Dados do piloto | Não há levantamento específico; a casa nasce com um catálogo básico padrão de barbearia/salão, e o dono cadastra, edita ou remove tudo no painel. |
| 4 | Condições comerciais do piloto | Adiado: fica fora deste PRD até haver página de vendas. |
| 5 | Prazo de cancelamento e remarcação | Padrão de 1 hora antes do início, alterável no painel do dono. |
| 6 | Lembretes | Dois, configuráveis pela casa; padrão de 24 horas e 2 horas antes. |
| 7 | “Confirmo que venho” | Sim, já na v1, com o status próprio **presença confirmada**. |
| 8 | “Sem preferência” de profissional | Primeiro profissional livre na ordem do cadastro. |
| 9 | Intervalo entre atendimentos | Configurável por serviço; padrão zero. |
| 10 | Papel do profissional | Pode bloquear e encaixar somente na própria agenda. |
| 11 | Fuso horário | A v1 usa só America/Sao_Paulo, mas o fuso já fica guardado por estabelecimento. |
| 12 | Volume de mensagens | Só transacionais por agendamento, sem teto fixo, com alerta à Logics em volume anômalo. |
| 13 | Identidade das mensagens | O texto começa com o nome da casa; o aceite de privacidade aparece no link de agendamento (redação final depende do [NOME]). |
| 14 | Retenção após o contrato | O dono exporta por 30 dias; aos 90 dias os dados são apagados, mantendo só o exigido por lei. |
| 15 | Suporte da Logics | Só acessa o painel com autorização do dono, e cada acesso fica registrado. |
| — | Padrões do produto | Todos os valores padrão ficam num único lugar de configuração, nunca espalhados pelo código; o que o dono pode mudar aparece no painel (RNF-12 e seção 9.1). |

### Perguntas ainda em aberto

1. **Nome comercial do produto.** O placeholder continua [NOME]. Link, QR, remetente das mensagens e a redação final do aceite de privacidade dependem do nome escolhido.

Nenhuma outra pergunta da versão 1.0 permanece em aberto. A especificação pode seguir com o [NOME] como placeholder até essa decisão.

---

## 14. Próximo passo

Este PRD alimenta as conversas de especificação: telas, estados, exceções, textos e o detalhamento do catálogo básico e dos modelos de mensagem. A única decisão de produto ainda aberta é o nome. Nenhuma escolha de linguagem, framework, banco ou hospedagem está implícita aqui; o OpenWA em https://wa.logics.com.br/ entra só como o provedor inicial do canal já em operação.
