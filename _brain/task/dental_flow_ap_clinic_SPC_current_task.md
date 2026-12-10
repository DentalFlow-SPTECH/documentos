---
kind: task
status: validated
---
# Tarefa atual — Revisão do Dental Flow

Em 09/12/2026, a Fase 7 integrou o executável, o login em cartão central e o texto até 150%. Após a aprovação das prévias, a equipe implementou a área do dentista, os vínculos entre clínicas e a administração técnica com cópias em Compose. [Planejamento, decisões e evidências](../../0_Context/c_delivery/dental_flow_ap_clinic_SPC_improvement_plan.md#5-fase-7--planejamento-de-09122026).

A execução técnica aprovou 22 cenários da UAT. O VLibras ficou bloqueado na contraprova registrada, e o aceite da equipe da clínica segue pendente. [Planilha de testes](../../1_SPC/d_quality/dental_flow_ap_clinic_SPC_uat.xlsx) · [Resultados e capturas](../../1_SPC/d_quality/evidencias_uat/resultado.md)

## Painel, Financeiro e vídeo — 09/12/2026

O Painel foi dividido entre a faixa Para resolver do Início, o Painel (atendimentos, pacientes, equipe e mapa de calor) e o Financeiro (extrato e tendência). Também há um vídeo de cerca de 36 s, gravado pelo teste automatizado, com o fluxo principal: cadastro, agendamento e atendimento concluído. [Registro](../../0_Context/c_delivery/dental_flow_ap_clinic_SPC_improvement_plan.md#6-painel-financeiro-e-vídeo-do-fluxo-principal--09122026)

## Administração: Suporte e Cópias de segurança — 09/12/2026

Depois da aprovação das prévias, a entrega trouxe:

- o pedido de ajuda da clínica, com a fila de respostas da equipe técnica;
- a aba de Cópias de segurança, com agenda configurável, ensaio semanal de restauração num banco separado e histórico;
- mudanças no backend (V12), na infra (serviço de cópias e concessão no `db-init`), no frontend e nesta documentação.

O ensaio real na demonstração local conferiu 24 tabelas e 2.419 registros. Na sequência, o botão Fechar dos painéis ganhou texto, conforme a prévia aprovada. A linha WhatsApp, Ligar e Ficha da consulta também passou a quebrar linha em telas estreitas e com texto ampliado. Continua pendente o teste com pessoas. [Registro](../../0_Context/c_delivery/dental_flow_ap_clinic_SPC_improvement_plan.md#administração-suporte-e-cópias-de-segurança)

## Histórico — Revisão de 08/12/2026

Em 08/12/2026, frontend `bb8ca62` e backend `0359c16` integraram a barra lateral verde-petróleo, permissões individuais, avisos e filtros de coluna. A demonstração validada usa `http://127.0.0.1:5183/` e um banco fictício separado. As seis branches antigas de frontend, documentação e infra já integradas à `main` foram removidas do remoto. [Plano, verificações e pendências](../../0_Context/c_delivery/dental_flow_ap_clinic_SPC_improvement_plan.md).

## Histórico — Publicação de containers

Em 12/11/2026, a entrega incluiu pipelines independentes de frontend e backend, imagens no Docker Hub e infra executável com `docker compose up`. [Fonte e evidências](../../1_SPC/e_operation/dental_flow_cd_infrastructure_SPC_container_delivery.md).

## Histórico — Entrega SDD

Revisão documental de 29/10/2026: [planilha e Markdown SDD](../module/dental_flow_ap_clinic_SPC_sdd.md) alinhados ao frontend integrado no commit `87fbfcd0148346079a5476bd37de54cbea5c4f5d`. Preserva IDs antigos e explicita módulos ausentes. Código do frontend não alterado nesta tarefa. Validação: lint, 32 unitários e build aprovados; 60 E2E aprovados, 12 ignorados, sem falha, com API simulada. Commit e push do repositório de documentos autorizados pelo usuário em 29/10/2026; publicação da aplicação fora desta entrega.

## Histórico da tarefa de 08/10/2026

O registro abaixo corresponde à demonstração antiga; rotas, armazenamento e escopo foram substituídos pelo frontend integrado atual.

Solicitação de 08/10/2026 implementada nas cinco entregas: listas compactas, formulários e Agenda; clínicas; finalização de consulta; relatório diário; relatório mensal e glosas. O usuário aprovou as telas e adotou os caminhos recomendados (“gostei siga todos os caminhos recomendados e faça a implementação”). [Entrega, decisões, evidência e limites](../../0_Context/c_delivery/dental_flow_ap_clinic_SPC_frontend_clinic_reports.md).

Os commits `7195584` no frontend e `acfcb0f` na documentação entraram na `main` por fast-forward em 08/10/2026. As branches que originaram esses commits foram removidas na limpeza de 08/12/2026.

Verificação em 08/10/2026: lint, 20 unitários, build normal e build Pages aprovados. E2E no servidor de desenvolvimento: 275 aprovados, 3 skips previstos e nenhuma falha (13,8 min). E2E na prévia `/frontend/`: 275 aprovados, 3 skips previstos e nenhuma falha (10,5 min).

Contrato preservado: `dental_flow_demo_v1`, versão 1, IDs e relações; campos e coleções novos são opcionais. Registros anteriores ficam sem clínica até vinculação manual. Procedimento realizado não gera Caixa.

Dependências abertas, para decisão do usuário:

- Eventual publicação em Pages.
- Controle de acesso das visões de doutor e dona (hoje telas locais) e demais itens que dependem de backend.
- Cadastro do catálogo de procedimentos e escolha do odontograma, ainda em [proposta](../../0_Context/c_delivery/dental_flow_ap_clinic_SPC_frontend_odontogram_procedures.md); editor de orçamentos mantém o seletor atual.
- Reabertura de relatório validado ou de consulta finalizada, catálogo de convênios, regras das operadoras, repasses e estoque por clínica.
- Rótulos de campo ficaram em 16 px (as imagens aprovadas usavam 14 px) por causa do teste de legibilidade existente.
- Divisão do bundle por rota (chunk JS em 615,62 kB).

Demonstração isolada com dados fictícios: gerador e servidor em `1_SPC/c_design/dental_flow_ap_clinic_SPC_frontend_clinic_reports/`, origem `http://127.0.0.1:4190/frontend/`.

O aprendizado desta entrega virou um [prompt reutilizável](../../0_Context/a_governance/dental_flow_ap_clinic_CHAT_frontend_generation_prompt.md) para gerar ou evoluir um frontend no mesmo padrão.

Preservar MVVM, CSS Modules, marca/IBM Plex Sans, snapshot versão 1 e relações. Ler os AGENTS, conferir Git e abrir somente as fontes pertinentes antes de retomar.
