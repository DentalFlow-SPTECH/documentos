---
kind: module
module: patient
---
# Pacientes

Em 08/12/2026, lista, cadastro, edição e ficha usam a API da clínica autenticada. A busca local aceita nome, CPF ou telefone. A ficha tem histórico de consultas e seus procedimentos. Pagamentos dos mapas do dia aparecem para quem tem a permissão de consulta financeira da ficha.

A lista reúne busca geral e filtros das colunas Paciente, Celular e CPF antes da paginação. A seleção dos valores de filtro fica na memória da tela.

O cadastro aberto pelo agendamento devolve a data, o horário e o dentista escolhidos ao salvar ou cancelar. Ao salvar, o formulário de agendamento já exibe o novo paciente selecionado.

## Situação e dados

A ficha permite inativar e reativar o paciente preservando o cadastro e as consultas marcadas. Novos agendamentos exigem paciente ativo. Registros existentes receberam situação ativa pela migração Flyway. A inativação não remove CPF, pagamentos nem vínculos.

O histórico de consultas usa `GET /patient/{id}/history`. A situação usa `PATCH /patient/{id}/status?active=`. O servidor restringe leitura e escrita à clínica da sessão e exige `PATIENT_PAYMENTS` para incluir os pagamentos no histórico.

## Verificação

`RegisterPatientServiceTest`, `MySqlIntegrationTest`, `forms.spec.js` e `real_api.spec.js` cobrem ficha, histórico, cadastro e inativação.

Em 11/12/2026, `forms.spec.js` confirmou em desktop e celular que cancelar devolve o horário livre selecionado e salvar devolve esse mesmo horário com o paciente novo. A navegação por teclado até o cadastro e de volta ao formulário também recuperou o horário.

[Plano de melhorias](../../0_Context/c_delivery/dental_flow_ap_clinic_SPC_improvement_plan.md) · [Documentação da interface](../../1_SPC/b_technical/dental_flow_ap_clinic_SPC_frontend_architecture.md)
