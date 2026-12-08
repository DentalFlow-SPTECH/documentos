---
kind: module
module: dashboard
---
# Painel

Na implementação de 08/12/2026, o Dentista abre o Painel para acompanhar o faturamento do mês, a previsão e as pendências da clínica. A tela usa o mockup aprovado em `frontend/design/propostas/painel/`.

## Regras

- O faturamento vem do bruto registrado nos mapas do dia. O resultado real desconta o custo das saídas de material do saldo dos mapas.
- Perda por faltas usa o preço cadastrado do procedimento das consultas com falta ou cancelamento.
- Pacientes atendidos contam uma vez no período. Novos tiveram o primeiro atendimento registrado no mês. Recorrentes já tinham um atendimento anterior na clínica.
- A previsão aparece no mês corrente, quando há mapa lançado. Usa a média por dia de atendimento e os dias da semana observados nas operações recentes.
- A tendência tem 12 meses com tabela disponível. A comparação usa o mês anterior e o mesmo mês do ano anterior. Mês sem mapa aparece como “Sem dados”.
- Pendências e pacientes para retorno se referem à data atual. O retorno lista pacientes ativos com atendimento há mais de seis meses e sem nova consulta aberta.
- Resultado real é da clínica toda porque o estoque não registra custo por dentista.
- A seção Convênios usa o mês do atendimento e o mesmo filtro de dentista do Painel. Ela mostra valores previstos com comprovantes pendentes, saldo de glosas em aberto ou em recurso e saldo encerrado com perda. A fila de prioridades abre a cobrança para tratamento.
- A seção exige consulta a Convênios. Cobranças sem valor informado aparecem na contagem e ficam fora da soma. A relação com o resultado dos mapas depende de conciliação financeira.

## Código e testes

A tela usa `GET /dashboard/overview?year=&month=&dentistId=` e amplia a lista de retorno com `GET /dashboard/recall`. O bloco Convênios usa `GET /insurance-claims/summary`. `GET /dashboard` segue com a view mensal para as integrações existentes.

Exercitado em `QueryClinicOverviewServiceTest`, `MySqlIntegrationTest`, `management.spec.js`, `insurance_claim.spec.js` e `real_api.spec.js`.

[Plano de melhorias](../../0_Context/c_delivery/dental_flow_ap_clinic_SPC_improvement_plan.md) · [Protótipo de outubro](../../0_Context/c_delivery/dental_flow_ap_clinic_SPC_frontend_clinic_reports.md)
