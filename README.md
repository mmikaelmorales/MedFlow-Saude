# 🏥 MedFlow Saúde

Sistema completo de gestão para clínicas, desenvolvido para unir agenda, prontuário, financeiro, faturamento, CRM e painéis em uma única plataforma.

O MedFlow nasceu da experiência de quem atua há mais de 16 anos em TI na área da saúde no Brasil — em planos de saúde e em sistemas de saúde — e de uma pós-graduação em Ciência de Dados e Inteligência Artificial. A ideia é simples: a clínica trabalha melhor quando o atendimento, o prontuário e as contas falam a mesma língua, com poucos cliques e com o sistema fazendo as contas.

---

## 🎯 Objetivo

Oferecer à clínica um sistema completo, com identidade própria (nome, logo e cores), que possa ser usado por mais de uma clínica de forma isolada, com perfis e permissões claros para recepção, médicos, diretoria, estoque e administração.

---

## 👤 Sobre o autor

**Mikael Morales** atua há mais de 16 anos em tecnologia da informação aplicada a planos de saúde e sistemas de saúde no Brasil. É pós-graduado em Ciência de Dados e Inteligência Artificial e desenvolveu o MedFlow Saúde como um sistema completo de gestão para clínicas — da marcação da consulta ao recebimento, passando pelo prontuário, pelo faturamento e pelo acompanhamento comercial.

- LinkedIn: [linkedin.com/in/mikael-morales-b471762b](https://linkedin.com/in/mikael-morales-b471762b)
- Site: [medflowsaude.com.br](https://medflowsaude.com.br)

---

## 🌐 Site institucional

A apresentação do produto, com as funcionalidades e o convite para uma demonstração, está em [medflowsaude.com.br](https://medflowsaude.com.br).

![Home do site institucional do MedFlow Saúde](imagens/01_site_institucional.png)

---

## 🖥️ O sistema

Acesso restrito, com e-mail e senha. Todas as ações são registradas, em linha com a LGPD.

![Tela de login do MedFlow Saúde](imagens/02_login.png)

### 🏠 Início

No primeiro acesso do dia, a equipe vê o que precisa de atenção: avisos, a agenda de hoje (pacientes marcados, confirmações, espera, faltas) e o resumo da agenda de amanhã, já separado por médico.

![Tela inicial com avisos e resumo da agenda](imagens/03_inicio.png)

### 📅 Agenda

A agenda organiza o dia da clínica por profissional, com calendário, filtros (unidade, convênio, turno) e status coloridos (agendado, confirmado, em espera, cancelado, atendimento concluído, entre outros). Dá para ver o dia, a semana, a lista ou a tabela. O sistema identifica primeira vez ou retorno, avisa conflito de horário, registra a chegada do paciente e oferece a atualização da etapa no CRM quando um horário é confirmado, faltou, cancelado ou reagendado.

Há também lista de espera, pendências do médico para dar baixa nos atendimentos que ficaram abertos, feriados da agenda e o envio da agenda do dia seguinte para cada médico.

![Agenda em visão de lista, com horários, status e filtros](imagens/04_agenda.png)

### 👤 Pacientes e prontuário

Cadastro completo do paciente, com busca por nome, CPF ou telefone (também na barra do topo, em qualquer tela), convênio ou particular, prioridades (como 60+ e acessibilidade) e acesso direto ao prontuário. O prontuário eletrônico é montado a partir de um modelo configurável — há modelo pronto para oftalmologia. Na ficha, a equipe emite documentos e guias TISS e acompanha as oportunidades do paciente no CRM.

![Lista de pacientes, com busca, convênio e acesso ao prontuário](imagens/05_pacientes.png)

![Ficha do paciente, com prontuário, documentos, guia TISS e oportunidades](imagens/06_ficha_paciente.png)

### 💰 Financeiro, faturamento e repasse

O financeiro reúne, no período, oportunidade prevista, venda fechada, produção, faturamento, recebido, a receber e o quadro por convênio, com impressão em PDF.

O faturamento acompanha cada guia da conferência até o recebimento: em conferência, liberada, enviada, faturada, recebida, glosada ou em recurso. O checklist é cadastrado por convênio e procedimento; item obrigatório pendente bloqueia a liberação e o envio, com exceção registrada. O recebimento pode ser parcial, e o sistema calcula sozinho o status.

O repasse médico é configurável, com memória de cálculo (bruto, descontos, líquido e percentual). A indicação de um procedimento — por exemplo, uma cirurgia — também entra nessa conta, com o percentual definido pela clínica. Nada é inventado: sem regra cadastrada, o valor aparece zerado e o aviso fica visível.

![Painel financeiro do mês, com faturamento, recebido, a receber e convênios](imagens/07_financeiro.png)

![Faturamento das guias, com etapas, checklist, valores e glosa](imagens/08_faturamento.png)

O médico pode acompanhar os próprios **ganhos do mês** (consultas, procedimentos, cirurgias e indicações), com a mesma conta do repasse: bruto, descontos, líquido, recebido e a receber. A diretoria ou o administrador liga ou desliga essa visão para cada médico.

### 🏥 Cirurgias e laudos

O médico agenda a própria cirurgia e preenche o laudo na mesma tela, a partir do prontuário: procedimento, olho, CID e convênio vêm do cadastro; as medidas clínicas o médico informa. Dá para salvar rascunho ou emitir o laudo em PDF, com a identidade da clínica. A recepção vê a lista e pode ajustar o horário na agenda.

![Lista de cirurgias e laudos, com procedimento, horário e situação](imagens/09_cirurgias.png)

### 🗂️ Painéis

Os painéis reúnem os gráficos da clínica por área: agenda, CRM, estoque e perfil dos pacientes. Dá para ver o mês atual, o mês anterior ou um período escolhido. Os números seguem regras explícitas — por exemplo, o tempo bloqueado não entra na ocupação — e a tela explica como cada indicador é calculado.

![Painéis, com os cartões de ocupação, faltas e cancelamentos](imagens/10_paineis.png)

## 📊 Dashboards

Além dos cartões, os painéis trazem os gráficos. As telas abaixo são de novembro de 2026, o mês do ambiente de demonstração com mais movimento na agenda.

A ocupação aparece em barras por médico e no gráfico dia a dia do mês.

![Dashboard de ocupação da agenda, com barras por médico e colunas dia a dia](imagens/11_paineis_ocupacao.png)

O funil de confirmações mostra, de um lado, os horários agendados, confirmados, que chegaram e que foram atendidos; do outro, a taxa de confirmação e a antecedência.

![Funil de confirmações da agenda](imagens/12_paineis_confirmacoes.png)

No perfil dos pacientes, as barras mostram os atendimentos e os pacientes diferentes por faixa etária. Esta tela trabalha só com totais: nenhum nome de paciente aparece.

![Perfil dos pacientes, com atendimentos e pacientes por faixa etária](imagens/13_paineis_perfil.png)

O painel de CRM traz o funil por etapa comercial, as barras por etapa de cada segmento e a conversão da consulta para exame ou cirurgia.

![Dashboard de CRM, com funil por etapa e barras por segmento](imagens/14_paineis_crm.png)

Na tela de Indicadores, o painel financeiro usa os mesmos conceitos da tela Financeiro e mostra a receita por convênio e particular, com barras. O print abaixo cobre os últimos 12 meses do ambiente de demonstração.

![Painel financeiro dos indicadores, com receita por convênio e particular](imagens/15_indicadores.png)

### 📈 CRM

O CRM acompanha as oportunidades da clínica em lista, kanban ou fila de trabalho: etapas do funil, responsável, prazo, prioridade e valor. Há totais de pipeline, ganho e perdido. A agenda e o CRM conversam: ao mudar o status de um horário, o sistema oferece a atualização da etapa. A fila de trabalho organiza a próxima ação da equipe, com prazos em atraso em destaque.

![CRM com tarefas do dia, pipeline e lista de oportunidades](imagens/16_crm.png)

### 📦 Estoque

O estoque controla produtos e lotes com validade, saldo, alertas de vencimento e de estoque baixo, e ações quando um lote está vencendo (descarte, transferência, devolução, priorizar o uso), registrando valor recuperado e valor perdido. Há entrada, saída e ajuste de inventário.

### 📝 Documentos médicos

Na ficha do paciente, no prontuário e no agendamento, o médico (e, na declaração de comparecimento, também a secretaria) emite atestado, declaração, receitas (incluindo receita de óculos), laudo, solicitações de exame e encaminhamento. O documento já sai com os dados do paciente, do médico (CRM e RQE) e da clínica, pronto para imprimir ou salvar em PDF, com opção de envio por WhatsApp. O histórico fica salvo na ficha, com reimpressão e reemissão.

### 💬 Assistente e outras funções

O **Assistente MedFlow** tira dúvidas de uso em português, com base na Ajuda do sistema. Ele não vê dados de pacientes e retira sozinho CPF, telefone e e-mail das perguntas.

A plataforma também inclui mensagens internas da equipe, relatórios, indicadores, histórico de versões (Novidades), ajuda por módulo e um aplicativo instalável no celular (PWA).

### 🔐 Permissões e multi-clínica

O acesso é por perfil (atendente, médico, diretoria, estoque e administrador), com permissões ajustáveis por tela. O médico vê a própria agenda e, quando a visão está ligada, só os próprios ganhos. Cada clínica tem os seus dados isolados, com marca própria (logo, cores e nome) no menu, no login e nos impressos. O registro de auditoria guarda login, visualização, criação e alteração.

---

## 🛠️ Tecnologias utilizadas

- Next.js e React
- TypeScript
- Tailwind CSS
- Prisma
- PostgreSQL

---

## 📌 Observação

As telas apresentadas neste repositório foram capturadas em ambiente de demonstração, com dados fictícios. Não há código-fonte neste repositório: o objetivo é apresentar o que o sistema faz, com o mesmo cuidado de um portfólio — texto claro e telas reais.

Para conhecer o produto ou solicitar uma demonstração: [medflowsaude.com.br](https://medflowsaude.com.br).
