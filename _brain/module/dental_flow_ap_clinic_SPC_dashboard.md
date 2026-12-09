---
kind: module
module: dashboard
---
# Painel

Em 09/12/2026, o Painel foi dividido conforme a opção A aprovada. O que pede ação foi para a faixa **Para resolver** do Início. O **Painel** ficou com atendimentos, pacientes, equipe e o mapa de calor. O **Financeiro** (`/financeiro`) ficou com o extrato do mês e a tendência. [Decisão e prévias](../../0_Context/c_delivery/dental_flow_ap_clinic_SPC_improvement_plan.md#6-painel-financeiro-e-vídeo-do-fluxo-principal--09122026)

O Painel de 08/12/2026, com faturamento, previsão e pendências numa tela só, foi substituído. As regras de cálculo abaixo continuam valendo.

## Regras

- O faturamento vem do bruto registrado nos mapas do dia. O resultado real desconta o custo das saídas de material do saldo dos mapas.
- Perda por faltas usa o preço cadastrado do procedimento das consultas com falta ou cancelamento.
- Pacientes atendidos contam uma vez no período. Novos tiveram o primeiro atendimento registrado no mês. Recorrentes já tinham um atendimento anterior na clínica.
- A previsão aparece no mês corrente, quando há mapa lançado. Usa a média por dia de atendimento e os dias da semana observados nas operações recentes.
- O Financeiro mostra os últimos seis meses com dados e uma tabela alternativa. A API continua entregando 12 meses.
- O extrato calcula Despesas e vales como bruto − saldo final − taxas de cartão.
- O mapa de calor conta só atendimentos concluídos, por dia da semana e hora, no mês escolhido.
- A faixa Para resolver filtra cada item pelas permissões efetivas e não aparece em "Todas as clínicas".
- A tendência na API tem 12 meses. A comparação usa o mês anterior e o mesmo mês do ano anterior. Mês sem mapa aparece como “Sem dados”.
- Pendências e pacientes para retorno se referem à data atual. O retorno lista pacientes ativos com atendimento há mais de seis meses e sem nova consulta aberta.
- Resultado real é da clínica toda porque o estoque não registra custo por dentista.
- A seção Convênios usa o mês do atendimento e o mesmo filtro de dentista do Painel. Ela mostra valores previstos com comprovantes pendentes, saldo de glosas em aberto ou em recurso e saldo encerrado com perda. A fila de prioridades abre a cobrança para tratamento.
- A seção exige consulta a Convênios. Cobranças sem valor informado aparecem na contagem e ficam fora da soma. A relação com o resultado dos mapas depende de conciliação financeira.

## Código e testes

A tela usa `GET /dashboard/overview?year=&month=&dentistId=`, lê as consultas do mês em `GET /appointment` para o mapa de calor e amplia a lista de retorno com `GET /dashboard/recall`. O bloco Convênios usa `GET /insurance-claims/summary`. `GET /dashboard` segue com a view mensal para as integrações existentes.

Exercitado em `QueryClinicOverviewServiceTest`, `MySqlIntegrationTest`, `management.spec.js`, `insurance_claim.spec.js`, `real_api.spec.js` e `test/unit/pages.test.js`. Código no frontend: `src/feature/dashboard/` (`dashboard_view.jsx`, `finance_view.jsx`, `todo_strip.jsx`, `charts.jsx`).

[Plano de melhorias](../../0_Context/c_delivery/dental_flow_ap_clinic_SPC_improvement_plan.md) · [Protótipo de outubro](../../0_Context/c_delivery/dental_flow_ap_clinic_SPC_frontend_clinic_reports.md)
