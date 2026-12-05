# Plano de melhorias — segurança, testes, acessibilidade, lacunas e Painel

Levantamento de 05/12/2026 sobre `main` atualizado nos quatro repositórios (backend `af9d31c`, frontend `a35b874`, documentos `b68b21c`, infra `a8241b7`). Nada foi alterado no código. Este documento é um rascunho para aprovação.

## 1. Diagnóstico

### Backend: o que existe e o que falta

A API Spring Boot (Java 21, arquitetura hexagonal) cobre o escopo atual: clínica, dentistas, procedimentos, pacientes, agenda, painel mensal, mapa do dia e estoque. Ela não cobre todos os requisitos originais. Pela auditoria da SDD, 45 dos 52 RFs estão presentes de forma total ou parcial.

| Lacuna | Situação hoje | Origem |
| --- | --- | --- |
| Usuários | Só cria (`POST /user`). Não lista, não edita, não bloqueia, não troca senha | RF-43 |
| Recuperação ou troca de senha | Não existe | README do frontend |
| Inativar paciente | Não existe | RF-15 |
| Histórico do paciente | A ficha não mostra consultas nem pagamentos, embora o banco tenha os dois | RF-13 |
| Conflito de horário | O frontend só avisa; a API aceita a sobreposição | RF-06 |
| Agenda por período | A API consulta um dia por chamada; a semana faz 7 chamadas | README do frontend |
| Auditoria | A tabela `auditoria` existe, mas nada a expõe | RF-34, RF-51 |
| Painel | Sem comparação entre meses, sem custo de material, sem receita perdida | Esta conversa |
| Orçamentos, odontograma, caixa | Ausentes desde a remoção da demonstração antiga | RF-16 a RF-25, RF-40 |

### JWT: não é usado

A autenticação é **HTTP Basic**. O frontend guarda `login:senha` em Base64 no `sessionStorage` e envia a senha em todas as requisições. A própria SDD registra isso como provisório até haver JWT.

### Outros riscos de segurança

| Risco | Onde |
| --- | --- |
| Senha legível por qualquer script na página (XSS = senha roubada) | `frontend/src/data/session.js` |
| Login sem limite de tentativas (força bruta) | `SecurityConfig.java` |
| Swagger e `/v3/api-docs` públicos | `SecurityConfig.java` |
| Log `TRACE` dos parâmetros SQL e `show-sql` no perfil padrão (expõe CPF e dados de pacientes no log) | `application.properties` |
| Senha do banco no arquivo versionado; API conecta como `root` | `application.properties`, `docker-compose.yml` |
| MySQL exposto em todas as interfaces (`0.0.0.0:3308`) | `docker-compose.yml` |
| nginx sem cabeçalhos de segurança (CSP, X-Frame-Options, nosniff, Referrer-Policy) | `frontend/docker/nginx.conf` |
| Sem política de senha | `RegisterUserService.java` |

### Testes e cobertura

| Parte | Hoje | Pedido |
| --- | --- | --- |
| Backend, testes unitários | **83 testes, todos passando** (rodado em 05/12/2026) | Unit |
| Backend, JaCoCo | **93,0% das linhas, 82,6% dos branches**. O build já exige 90% e 80% | 50% |
| Backend, E2E/integração | Não há teste contra MySQL real (o H2 não roda a view `vw_dashboard_mensal`) | E2E |
| Frontend, unitários | 32 testes, sem medição de cobertura | Unit |
| Frontend, E2E | 60 com API simulada (Playwright, desktop e celular, axe); 2 contra a API real | E2E |

A exigência de 50% no JaCoCo já está atendida com folga. Falta E2E de ponta a ponta contra o sistema real e falta medir a cobertura do frontend.

### Kit de frontend

O frontend não tem `PRODUTO.md`, `DESIGN.md` nem `design/correcoes.md`, e o kit não está instalado no projeto. A identidade "direção A · Conversa" já está aprovada; o kit tem até um PRD derivado dela (`prds/sistema-clinica-conversa`). Pendências de acessibilidade já conhecidas pela SDD:

- Alvos de toque menores que 44 px: botão `sm` com 38 px, chips com 40 px, alguns links com 36 px.
- Borda dos campos (`--input`) sobre o cartão abaixo de 3:1; texto de exemplo (`#8A9397`) abaixo de 4,5:1.
- Pacote JavaScript de 658 kB, sem divisão por rota.

## 2. Plano por fases

Cada fase termina com os testes e o verificador do kit rodados, e com as evidências registradas. Telas novas ou alteradas são mostradas em imagem antes de ir para o código.

### Fase 0 — Preparação e diagnóstico com o kit (sem mudança visual)

1. Instalar o kit no frontend: `node ../kit-frontend/bin/kit.mjs instalar`.
2. Criar `PRODUTO.md` (públicos: dona/dentista e recepção) e `DESIGN.md` documentando a identidade atual, sem redesenhar.
3. Rodar `kit.mjs verificar` em todas as telas (1440, 768, 375 e 320 px) e entregar o diagnóstico com capturas.

### Fase 1 — Segurança

| Item | Como |
| --- | --- |
| JWT | `POST /auth/login` devolve um token de acesso de 15 min. O token de renovação fica num cookie `HttpOnly`, `Secure` e `SameSite=Strict`, com rotação. `POST /auth/refresh` e `POST /auth/logout` (revoga). O frontend guarda o token só em memória e nunca guarda a senha. Mantém a regra dos 30 min de inatividade |
| Força bruta | Bloqueio de 15 min após 5 tentativas erradas por login e IP. Resposta genérica, sem dizer se o usuário existe |
| Senhas | Mínimo de 8 caracteres e diferente do login; rota para trocar a própria senha |
| Usuários | Listar, editar perfil e desativar. Desativar revoga os tokens |
| Configuração | Swagger só no perfil `dev`; logs sem parâmetros SQL; credenciais só por variável de ambiente; usuário MySQL próprio com permissões mínimas; porta do banco em `127.0.0.1` |
| nginx | CSP, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy`; HSTS quando houver HTTPS |
| Auditoria | Gravar login, falhas de login e alterações de cadastro na tabela `auditoria`, que já existe |

Mudança visual pequena: mensagens de bloqueio na tela Entrar e as telas novas de usuários e senha (imagens na fase 4).

### Fase 2 — Testes

- Backend: testes de JWT, bloqueio de tentativas, perfis e isolamento entre clínicas. Integração com **Testcontainers + MySQL 8.4** usando o SQL da infra, o que cobre a view do painel. Manter o mínimo atual do JaCoCo (90% e 80%, acima dos 50% pedidos).
- Frontend: medir a cobertura dos testes unitários (`node --test --experimental-test-coverage`) com mínimo de 50%.
- E2E de ponta a ponta: Playwright contra o sistema no Docker (login com JWT, agendar, dar baixa, lançar mapa, painel), rodando no CI.

### Fase 3 — Painel novo (imagens na seção 3)

- Backend: ampliar `GET /dashboard` com comparação com o mês anterior e o mesmo mês do ano anterior, previsão de fechamento, resultado real (com custo de material), receita perdida, série dos últimos 12 meses, procedimentos, formas de pagamento, pacientes novos e recorrentes, lista de reativação e pendências.
- Frontend: nova tela seguindo `references/padroes/painel.md` do kit (uma pergunta por tela, até 4 indicadores, título do gráfico com a resposta, tabela como alternativa ao gráfico, pendências com atalho).

### Fase 4 — Lacunas funcionais (cada uma com imagem antes do código)

1. Usuários: lista, desativar e trocar senha.
2. Inativar paciente.
3. Histórico do paciente: consultas, procedimentos e pagamentos.
4. Conflito de horário bloqueado pela API, com mensagem clara na agenda.
5. Agenda por período (`?from=&to=`): uma chamada por semana.

### Fase 5 — Acessibilidade e UX pelo kit

Corrigir o que o verificador da fase 0 apontar: alvos de 44 px, contraste de bordas e textos de exemplo, divisão do pacote por rota e roteiro manual de teclado e leitor de tela. Toda reprovação entra em `design/correcoes.md`.

### Fora do plano até decisão

- Orçamentos, odontograma e caixa (RF-16 a RF-25, RF-40): módulo grande, precisa de decisão de escopo.
- Meta mensal de faturamento, ocupação da agenda (precisa do expediente dos dentistas) e repasse por dentista: precisam de dados novos.

## 3. Proposta do Painel

Arquivos em `frontend/design/propostas/painel/`: `painel.html` (fonte) e as capturas `atual-*.png` e `proposta-*.png` (1440 × 900 e 375 × 812). Os números são os dados fictícios de outubro do banco de demonstração. A lista "Pacientes para chamar de volta" usa nomes inventados, porque a demonstração só tem dados a partir de agosto. Os três primeiros meses do gráfico aparecem vazios pelo mesmo motivo.

| Atual | Proposta |
| --- | --- |
| ![Painel atual](../../../frontend/design/propostas/painel/atual-desktop.png) | ![Painel proposto](../../../frontend/design/propostas/painel/proposta-desktop.png) |

O que muda:

- **Topo:** uma frase com a previsão do mês e a comparação com setembro, mais a barra de ritmo.
- **Quatro indicadores, todos com comparação:** faturamento; resultado real, já descontado o material; dinheiro perdido com faltas; pacientes atendidos e novos.
- **Gráfico:** a tendência dos meses substitui as barras de cada dia.
- **"Precisa da sua atenção":** pendências com botão de atalho.
- **Tabelas:** por dentista e por procedimento.
- **Pagamentos:** formas de pagamento com o custo das taxas.
- **Reativação:** pacientes para chamar de volta, com botão de WhatsApp.
- **Saem:** a produção do laboratório, o gráfico diário e o donut de consultas.
