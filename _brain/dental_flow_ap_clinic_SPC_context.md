---
kind: context
---
# Contexto do Dental Flow

Aplicação acadêmica para clínica odontológica. Referência atual: frontend integrado à API, commit `87fbfcd0148346079a5476bd37de54cbea5c4f5d`, inspecionado em 29/10/2026. Escopo: Entrar, Hoje, Agenda, Pacientes, Clínica (dentistas, procedimentos e criação de acesso), Painel, Mapa do dia e Estoque (materiais/equipamentos). [SDD atual](module/dental_flow_ap_clinic_SPC_sdd.md).

`frontend`, `documentos`, `backend` e `infra` são repositórios independentes e ficam lado a lado. Backend atual usa Java/Spring Boot; sua implementação não foi reauditada nesta revisão documental.

Decisão confirmada: React + Vite + JavaScript/JSX + CSS Modules + MVVM. [Implementação e verificação atuais](../0_Context/c_delivery/dental_flow_ap_clinic_SPC_frontend_refactor.md).

Os dados vêm da API. DENTISTA e RECEPCIONISTA recebem a clínica em `/auth/me`. `POST /auth/login` devolve um JWT de 15 minutos mantido em memória e grava o cookie HttpOnly `df_refresh`. A renovação usa rotação e detecta reuso. Cinco erros por login ou por IP bloqueiam a entrada por 15 minutos com HTTP 429. A inatividade de 30 minutos encerra a sessão. O Flyway versiona o banco, incluindo as preferências de texto, tema e VLibras por usuário, e a tabela `auditoria` registra eventos de acesso. Orçamento e odontograma, caixa independente, relatórios antigos e tela de auditoria têm fontes históricas no Git e na comparação da SDD.

Interface atual: português brasileiro, direção A · Conversa, Figtree, tokens semânticos em `src/style/tokens.css`, CSS Modules e componentes próprios com primitivos Radix. Conflito de agenda apenas avisa; estoque valida saída contra saldo. Acessibilidade tem evidência automatizada e pendências explícitas, não certificação integral.

As fichas são resumos. Decisões do usuário e especificações pertinentes devem ser distinguidas de exemplos, propostas e comportamento demonstrativo. Evidência local não equivale a publicação ou entrega integrada.
