---
kind: module
module: agenda
---
# Agenda

Em 08/12/2026, a Agenda consulta semana, três dias ou mês em uma requisição `GET /appointment?from=&to=`. Os dois limites são inclusivos e o período tem até 31 dias. A consulta por `date` continua atendendo Hoje e os formulários.

## Regras

- A API usa o intervalo de cada consulta e a duração cadastrada do procedimento, com 30 minutos quando não há duração válida. Horários adjacentes são permitidos. Faltas e cancelamentos liberam o horário.
- A gravação bloqueia o dentista em transação para validar reservas concorrentes. Sobreposição retorna HTTP 409 e o formulário orienta escolher outro horário.
- A API compara o início de uma reserva nova ou alterada com seu relógio e recusa horários passados com HTTP 409 (`AGD002`). A situação e as observações de consultas antigas podem ser atualizadas com a reserva mantida.
- A reserva exige paciente ativo. A inativação preserva as consultas anteriores.
- A Agenda usa grade semanal quando o espaço comporta os cartões. Em celular ou com texto ampliado, mostra uma lista por dia com horários e situações. Período, dentista e consulta selecionada ficam na URL.
- Se o paciente é cadastrado durante o agendamento, o formulário recupera a data, o horário e o dentista ao voltar. Após salvar, o paciente recém-cadastrado já fica selecionado.
- Consulta, criação, remarcação, confirmação e baixa, cancelamento e falta têm permissões próprias. Remarcar pelo formulário preserva a situação da consulta no servidor.
- Avisos de situação expiram automaticamente e mudanças sucessivas na mesma consulta substituem o aviso anterior.
- O painel da consulta fecha pelo botão "× Fechar". Os botões WhatsApp, Ligar e Ficha dividem a largura e quebram linha quando falta espaço ou o texto está ampliado, também no cartão lateral do Início (09/12/2026). [Registro](../../0_Context/c_delivery/dental_flow_ap_clinic_SPC_improvement_plan.md#administração-suporte-e-cópias-de-segurança)

## Código e testes

`frontend/src/feature/agenda/`, `RegisterAppointmentService`, `AppointmentController` e `RegisterAppointmentRepositoryImpl`. `MySqlIntegrationTest` cobre a consulta por período, os conflitos e duas reservas simultâneas. `agenda.spec.js` e `forms.spec.js` exercitam a interface.

Em 11/12/2026, `mvn -o -B -ntp verify` aprovou 148 testes, incluindo a recusa por HTTP no MySQL descartável ao criar ou remarcar uma consulta em horário passado. Os cenários de regressão de `forms.spec.js` passaram no Edge sobre o build Pages, tanto no desktop quanto no celular. Eles cobrem horário preenchido manualmente e a jornada por um horário livre até cancelar ou salvar o cadastro e concluir o agendamento.

[Plano de melhorias](../../0_Context/c_delivery/dental_flow_ap_clinic_SPC_improvement_plan.md) · [Documentação da interface](../../1_SPC/b_technical/dental_flow_ap_clinic_SPC_frontend_architecture.md)
