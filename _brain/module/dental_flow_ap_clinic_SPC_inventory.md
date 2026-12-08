---
kind: module
module: inventory
---
# Estoque

Em 08/12/2026, as listas integradas à API paginam depois de aplicar a busca e os filtros por coluna. Materiais têm filtros de nome, saldo e situação. Equipamentos têm filtros de nome, quantidade de usos e custo por uso. O histórico de movimentações filtra por tipo e data. Cada aba preserva os seus filtros durante a visita à tela.

A matriz individual separa consulta, criação, edição e movimentação. Cadastrar um material com saldo inicial exige permissão para movimentar. Contas que só consultam abrem materiais e histórico com os controles de gravação ocultos.

Estado em 08/10/2026, após a [entrega de listas compactas, clínicas, finalização e relatórios](../../0_Context/c_delivery/dental_flow_ap_clinic_SPC_frontend_clinic_reports.md): lista compacta com oito materiais por página e movimentos do material em páginas de seis. O Estoque não foi dividido por clínica. O Painel mostra somente a quantidade de materiais abaixo do mínimo, com atalho para o filtro.

Acabamento de 08/10/2026: resumo de saldo e cartões móveis de material seguem as bordas, raios e espaçamentos da versão A. [Entrega/evidências](../../0_Context/c_delivery/dental_flow_ap_clinic_SPC_frontend_record_selection.md).

Decisão confirmada: não permitir saldo negativo. A saída precisa de quantidade inteira positiva e motivo, valida o saldo atual novamente dentro da operação e pode chegar exatamente a zero. Gravar saldo, movimento e auditoria juntos. Entrada não gera pagamento e saída não gera lançamento de Caixa.

Código no `frontend`: `src/feature/inventory/{model,repository,view_model,view}`. [View](../../../frontend/src/feature/inventory/view/inventory_view.jsx) e [ViewModel](../../../frontend/src/feature/inventory/view_model/use_inventory_view_model.js) separados; Model/Repository usam a sessão transacional compartilhada. Verificações estruturais, unitárias e builds aprovados; resultado integrado no plano.

Regressões: `test/e2e/demo.spec.js`, `usability.spec.js`; teste sem navegador de saldo/gravação atômica em `test/unit/clinic_session.test.js`.

[Arquitetura](../../1_SPC/b_technical/dental_flow_ap_clinic_SPC_frontend_architecture.md) · [Plano/evidências](../../0_Context/c_delivery/dental_flow_ap_clinic_SPC_frontend_refactor.md)

Precisão, lotes, vencimento, ajustes e custeio do produto integrado continuam pendentes. A regra de saldo de estoque não se aplica automaticamente ao Caixa.
