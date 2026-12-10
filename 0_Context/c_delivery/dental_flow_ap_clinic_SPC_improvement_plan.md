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

### Fase 6 — Menu lateral e configurações da conta

Prévias aprovadas pelo usuário em 08/12/2026. O menu do computador terá Início fixo na tela Hoje, grupos Atendimento e Gestão expansíveis individualmente e modo recolhido com ícones. As opções respeitam as permissões de Dentista e Recepcionista. A navegação por abas continua disponível no celular.

- Configurações no menu da conta para ajustar o texto de 100% a 200%, escolher entre Claro, Escuro e Alto contraste e mostrar o atalho do VLibras. A tela dá retorno ao salvar, permite restaurar os padrões e mostra uma prévia da leitura.
- Preferências gravadas por usuário autenticado e recuperadas ao entrar ou recarregar. A tela de segurança abre o fluxo existente de troca de senha.
- VLibras em um quadro isolado para traduzir instruções da interface da tela atual. O quadro recebe conteúdo de ajuda previamente definido, sem prontuários, senhas ou informações de sessão.
- Verificar os dois perfis, teclado, larguras desktop e mobile, reabertura da conta, persistência e restauração das preferências e acesso ao formulário de senha.
- Depois das verificações, integrar as fases do plano à `main` de frontend, backend, documentos e infra. Remover branches e worktrees do trabalho que já estiverem integradas e diretórios temporários confirmados como sem uso.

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

## 4. Execução em 08/12/2026

- **Fases 0 a 2.** O histórico do Claude e a branch `feat/plano-melhorias` registram a instalação do kit, o diagnóstico, a autenticação JWT, a cobertura e o CI. O novo fluxo também confere no servidor se a sessão do token de acesso permanece ativa.
- **Fase 3.** O Painel aprovado consome `GET /dashboard/overview`. O contrato mensal anterior continua disponível. A nova visão compara o mês com o anterior e com o mesmo mês do ano anterior, lê as pendências da clínica e fornece 12 meses para o gráfico e a tabela. Previsão aparece no mês corrente e usa a média registrada por dia de atendimento.
- **Fase 4.** Prévia aprovada em 08/12/2026. Acessos da clínica têm criação, edição de perfil, desativação e reativação. A conta permite trocar a própria senha. Pacientes têm situação e histórico, com pagamentos para Dentista. A agenda lê o período em uma requisição e rejeita sobreposições no servidor.
- **Fase 5.** Prévia aprovada em 08/12/2026. O frontend divide o JavaScript por rota, usa fontes em rem, aumenta alvos de toque e reforça bordas e foco. A Agenda se apresenta em lista quando o espaço da grade fica apertado.

O estado integrado está nas fichas de [Painel](../../_brain/module/dental_flow_ap_clinic_SPC_dashboard.md), [Agenda](../../_brain/module/dental_flow_ap_clinic_SPC_agenda.md), [Pacientes](../../_brain/module/dental_flow_ap_clinic_SPC_patient.md) e [Acesso](../../_brain/module/dental_flow_ap_clinic_SPC_access.md).

### Validação

| Verificação | Resultado |
| --- | --- |
| `mvn -B -ntp -o verify` | 127 testes aprovados, incluindo 10 com MySQL 8.4 no Testcontainers. JaCoCo com 93,07% das linhas e 82,45% dos ramos. |
| `npm run check` e `npm run build:pages` | Lint, 41 testes unitários e builds aprovados. O arquivo inicial de JavaScript saiu de cerca de 658 kB no diagnóstico para 557 kB minificados, com as telas carregadas por rota. O Vite ainda emite o aviso do limite de 500 kB. |
| `npm run coverage` | 68 cenários Playwright aprovados, 12 pulos previstos por projeto ou pela API usada e 85,96% de cobertura de linhas na repetição após a correção dos scripts. |
| Playwright com `E2E_REAL_API=1` | Dois cenários aprovados no desktop com MySQL temporário e dados fictícios. Cadastro, agendamento, baixa, fechamento do mapa e leitura do Painel da dentista. |
| Verificador do kit com axe | 19 telas abertas em 1440 × 900, 768 × 1024, 375 × 812 e 320 × 256, sem falhas na última medição de cada tela. Checagens adicionais confirmaram navegação por Tab, tabela por teclado, cores forçadas e fonte em 200% na Agenda e no Estoque. |

O Painel de outubro exibiu R$ 40.750,00 de faturamento e R$ 26.445,50 de resultado real, após descontar R$ 4.584,50 de material. A API retornou HTTP 409 quando duas reservas tentaram ocupar o mesmo horário. O teste de sessão confirmou que o token anterior à troca de senha é recusado.

O kit sinalizou avisos de composição, caminhos de volta e marcadores coloridos no gráfico de pagamentos. Os nomes das formas de pagamento, valores e percentuais também aparecem em texto.

Na conferência da entrega, o `.gitignore` passou a ignorar apenas o relatório `coverage/` da raiz do frontend. Os dois scripts em `test/coverage/` agora aparecem para inclusão no Git. O comando de cobertura chama o Playwright pelo Node, com os mesmos argumentos no Windows e no Linux.

### Execução da Fase 6

- O menu lateral foi integrado às rotas existentes. Início leva a Hoje, o grupo Atendimento contém Agenda e Pacientes e o grupo Gestão usa os destinos permitidos pelo perfil. Os grupos também funcionam no modo em ícones. No celular, as abas continuam sendo o ponto de entrada.
- Configurações da conta ficam no menu do perfil. A tela aplica e grava o tamanho do texto, o tema e o atalho do VLibras. Restaurar padrão recupera 100%, Claro e VLibras desativado. Segurança abre o formulário existente de troca de senha.
- A API grava as preferências por usuário do JWT em `preferencia_usuario`, criada pelo Flyway V5. O limite de entrada foi alinhado ao plano, com cinco falhas por login ou IP e bloqueio de 15 minutos.

| Verificação | Resultado |
| --- | --- |
| `mvn -B -ntp -o verify` | 128 testes aprovados, com 11 de integração em MySQL 8.4 e os limites do JaCoCo atendidos. A integração verificou preferências padrão, validação de entrada, persistência e isolamento por conta. |
| `npm run check` e `npm run build:pages` | Lint, 43 testes unitários e builds aprovados. |
| `npm run coverage` | 75 cenários Playwright aprovados e 15 pulos previstos. Cobertura combinada de 86,60% das linhas, com piso de 80%. |
| Playwright com `E2E_REAL_API=1` | Três cenários aprovados na stack Docker de validação com nginx, API e MySQL. O novo cenário altera a preferência, recarrega a tela e restaura o padrão. |
| Acessibilidade | Axe sem violações no Início e nas Configurações avaliados. As duas telas passaram pelas regras do kit em quatro larguras, com avisos de composição e sobreposição do botão flutuante no Início para celular. Verificados teclado e configurações a 200% em 320 px sem rolagem horizontal. |
| VLibras | O widget e o avatar oficiais carregaram no quadro isolado. O serviço oficial de tradução respondeu HTTP 500 durante a chamada do widget e numa consulta direta. [Documentação do widget](https://vlibras.gov.br/doc/widget/functionalities/text-translation.html) |

Na aferição desta fase, os testes unitários isolados cobriram 15,82% das linhas do frontend. A revisão abaixo acrescenta testes e registra a nova medição.

### Revisão da navegação, permissões e filtros

1. **Avisos e confirmações.** Temporizador independente por aviso. O computador mostra os avisos no canto superior direito (antes no inferior; mudado em 09/12/2026 porque cobria as ações do painel da consulta) e o celular abaixo do cabeçalho. A Agenda mantém um aviso por consulta e exibe Desfazer quando a ação pode ser revertida. Formulários usam uma confirmação do Dental Flow para o descarte ao navegar dentro do sistema. O WhatsApp ganha um verde mais vivo no escuro.
2. **Permissões por pessoa.** Em Acessos da clínica, o Dentista pode atribuir consulta, criação, edição e ações específicas por conta. O menu verde-petróleo esconde destinos indisponíveis e grupos sem opções. O servidor aplica as permissões, restringe o escopo à clínica e revoga sessões quando a seleção muda. O Flyway V6 guarda as diferenças em relação ao perfil. A gestão de usuários permanece com o Dentista. Mapa do dia exige vínculo com um dentista.
3. **Filtros por coluna.** As listas de Pacientes, Acessos da clínica, Dentistas, Procedimentos, Materiais, Equipamentos, Movimentações e Mapa do dia permitem selecionar valores e ordenar. Os filtros atuam antes da paginação e combinam com a busca geral onde disponível. Os totais do Mapa do dia continuam referentes ao mês. No celular, os filtros aparecem acima dos registros.
4. **Validação.** `npm run coverage:unit` alcançou 70,29% das linhas com 65 testes. O relatório inclui os 83 arquivos de `src`, com zero para arquivos que a suíte não executa. `npm run coverage` alcançou 90,32%, com 95 cenários Playwright aprovados e 15 pulos previstos. `mvn verify` aprovou 131 testes, sendo 13 com MySQL 8.4, com 93,57% de linhas e 83,10% de ramos no JaCoCo. Três cenários E2E passaram com a API real. A delegação de consulta do Estoque também foi verificada no navegador com MySQL. A tela de permissões passou no axe com 320 px e texto a 200%, e seus rótulos e estados apareceram na árvore de acessibilidade do navegador.
5. **Ambiente para teste.** A revisão foi executada em `http://127.0.0.1:5183/` com nginx, API e MySQL de demonstração em um projeto Docker separado. As capturas do Painel de outubro mostram R$ 40.750,00 de faturamento e R$ 26.445,50 de resultado real com a sidebar aprovada.

O aceite com pessoas e leitor de tela continua aberto. O widget oficial do VLibras abriu no quadro isolado e a seleção de uma orientação gerou uma requisição ao serviço de tradução. O serviço respondeu HTTP 500 (`Translation Core Unavailable`) no reteste desta revisão. A demonstração usa HTTP local. HTTPS, HSTS e credenciais de produção dependem do ambiente de implantação.

#### Retorno em Acessos e Conta em 10/12/2026

Acessos da clínica recebeu o mesmo link para Clínica usado em Dentistas e Procedimentos. Se a conta puder gerir usuários mas não consultar Clínica, o link leva para Hoje. Em Configurações da conta, Voltar recupera a tela anterior com os parâmetros do endereço. Em acesso direto, usa Hoje ou Administração do sistema de acordo com o perfil. Em Trocar minha senha, o link e Cancelar retornam a Acessos ou Configurações conforme a origem. Configurações é o destino ao abrir a senha por endereço direto.

`npm run check` aprovou lint, 92 testes unitários e o build. `npm run build:pages` foi aprovado. `npm run test:e2e` registrou 132 aprovações e 26 pulos previstos pela configuração. O Edge com API simulada verificou os retornos, o foco no título, a confirmação de descarte e as três telas em 1440 × 900 e 375 × 812. O axe não apontou violações nessas capturas.

O verificador do kit terminou sem falhas. Sinalizou a repetição de Clínica no menu e no cabeçalho em Acessos, os controles preenchidos da barra lateral e os cartões internos de Configurações. Também sinalizou rolagem lateral na lista de Acessos em desktop com fonte a 200%. Com o link de retorno oculto em uma contraprova, a página manteve a mesma largura de 1687 px. O ensaio usou emulação de celular e dados fictícios. Leitor de tela real e dispositivos físicos ficaram fora da verificação.

### Revisão do Painel — cobranças de convênio

Prévia aprovada em 08/12/2026. O bloco de convênios fica acima da evolução mensal e abre as cobranças prioritárias. A cobrança é registrada pelo atendimento de convênio de um mapa fechado e tem valor próprio. [Fluxo histórico](dental_flow_ap_clinic_SPC_frontend_clinic_reports.md)

| Indicador | Regra |
| --- | --- |
| Comprovantes pendentes | Valor previsto das cobranças do período que aguardam os documentos necessários para o envio. |
| Glosas em aberto | Saldo recusado pela operadora em cobranças com tratativa pendente. Em glosa parcial, conta apenas a parte recusada. |
| Perda confirmada | Saldo glosado em cobranças encerradas sem recuperação daquele valor. |

A fila mostra procedimento, convênio, valor e situação. O detalhe apresenta guia, prazo, motivo, comprovantes pendentes, valor glosado, valor recuperado e histórico das ações. Uma cobrança em recurso permanece na glosa em aberto até a recuperação ou o encerramento. Valores desconhecidos são identificados e ficam fora da soma. [Envio de documentos e recurso de glosa no padrão TISS](https://www.gov.br/ans/pt-br/assuntos/prestadores/padrao-para-troca-de-informacao-de-saude-suplementar-2013-tiss/padrao-tiss_componente-organizacional_202611.pdf#page=19)

1. **Registro.** O Flyway V7 cria a cobrança por atendimento e o histórico. Para registrar o envio é necessário informar a guia, o valor e resolver as pendências de comprovantes. O sistema acompanha ações realizadas junto à operadora.
2. **Fila.** Gestão → Convênios permite alterar o mês do atendimento, filtrar as colunas e abrir a ficha. O detalhe reúne preparação, retorno, recurso, recuperação e encerramento. A matriz de acessos separa consulta, registro e atualização por pessoa.
3. **Painel.** O resumo usa os registros da clínica, o mês do atendimento e o filtro de dentista da tela. Em glosa parcial, entra apenas a parcela recusada. A recuperação diminui o saldo e o encerramento transfere o saldo restante para perda confirmada.

A relação com o Resultado real depende da conciliação com os valores lançados no Mapa do dia. [Painel](../../_brain/module/dental_flow_ap_clinic_SPC_dashboard.md) · [Convênios](../../_brain/module/dental_flow_ap_clinic_SPC_report.md)

| Verificação | Resultado |
| --- | --- |
| `mvn -B -ntp -o verify` | 132 testes aprovados, com 14 integrações em MySQL 8.4. JaCoCo com 93,79% das linhas e 81,81% dos ramos. |
| `npm run check` e `npm run build:pages` | Lint, 69 testes unitários e os dois builds aprovados. |
| `npm run coverage` e `npm run coverage:unit` | 99 cenários com API simulada aprovados, 17 pulos previstos. Cobertura de linhas de 87,34% na execução combinada e 65,87% na unitária. |
| Playwright com `E2E_REAL_API=1` | Os quatro cenários passaram na demonstração com nginx, API e MySQL. A ficha manteve o histórico após recarregar. Dos R$ 150,00 glosados, a recuperação de R$ 70,00 deixou R$ 80,00 de perda confirmada após o encerramento. |
| Kit, axe e teclado | Zero falhas do kit nas quatro telas avaliadas. O Painel, a fila, o detalhe e o formulário passaram no axe em 320 px com texto em 200%, sem rolagem horizontal da página. A fila abre por teclado e devolve o foco ao botão quando o filtro fecha. |
| Leitor de tela | Orca no Chromium em ambiente virtual anunciou o link do Painel, o filtro, uma opção de atendimento e o estado inválido do campo Convênio. A descrição da mensagem de erro apareceu na árvore de acessibilidade. O aceite com pessoas da clínica permanece pendente. |
| VLibras | O widget oficial abriu na tela de Convênios. A seleção de uma orientação pública retornou HTTP 500 do serviço de tradução (`Translation Core Unavailable`). |

Os avisos do kit referem-se à densidade da primeira dobra do Painel, aos controles da barra lateral, à posição inicial do foco após a navegação e às cores do gráfico de pagamentos. A troca de rota leva o foco ao título. A lista de pagamentos identifica cada cor com nome, valor e percentual.

A demonstração de outubro, em `http://127.0.0.1:5183/`, tem R$ 2.380,00 de cobranças com comprovantes pendentes e uma cobrança desse grupo ainda sem valor informado, R$ 840,00 de glosas em aberto e R$ 80,00 de perda confirmada. Os valores são dos registros fictícios do MySQL de demonstração.

A `main` recebeu o backend `a4cfbc6` e o frontend `e20d1f3`. O GitHub concluiu os testes e publicou as duas imagens no Docker Hub para AMD64 e ARM64. No CI do frontend, os quatro fluxos com API real passaram e a cobertura unitária foi de 65,88%. [Pipeline do backend](https://github.com/DentalFlow-SPTECH/backend/actions/runs/48183257933) · [Pipeline do frontend](https://github.com/DentalFlow-SPTECH/frontend/actions/runs/48184984103)

### Reteste do VLibras e ensaio HTTPS

- **VLibras.** O reteste de Convênios abriu o widget oficial e a seleção de uma frase pública voltou a receber HTTP 500 (`Translation Core Unavailable`). A resposta do serviço continua pendente para o aceite da tradução. [Fluxo documentado pelo VLibras](https://www.vlibras.gov.br/doc/widget/functionalities/text-translation.html)
- **HTTPS.** Um nginx descartável com certificado de teste encadeado a uma autoridade local confirmou redirecionamento HTTP 308, HSTS na página, nos arquivos estáticos, no quadro de Libras e na API, além de login, renovação com rotação e saída. A sessão usou cookie `Secure`, `HttpOnly` e `SameSite=Strict`. O ensaio detectou dois cabeçalhos HSTS na resposta da API quando o nginx e o Spring os enviavam. A configuração validada definiu o nginx como ponto único para aplicar HSTS. A implantação ainda requer o domínio, o certificado válido e os segredos do ambiente de produção.

O aceite com a equipe usa a demonstração fictícia em `http://127.0.0.1:5183/`.

1. Na Recepção, abrir Agenda e Pacientes com Tab e Enter, conferir os destinos permitidos e fechar um diálogo com Esc. Registrar o controle para o qual o foco voltou.
2. Como Dentista, abrir o Painel de outubro, acessar uma cobrança prioritária, filtrar a fila por situação e abrir a ficha. Conferir se a operadora, o valor glosado e o próximo passo ficam claros.
3. Em Configurações, aumentar o texto a 200%, conferir a leitura das duas jornadas no dispositivo da pessoa avaliadora e restaurar o padrão. Se a pessoa usa leitor de tela, percorrer os títulos e provocar um erro de preenchimento para verificar o anúncio no equipamento habitual. Registrar dispositivo, tecnologia assistiva e qualquer passo em que houve dificuldade.

### Ensaio técnico do aceite em 09/12/2026

- O ensaio encontrou perda de foco ao fechar com Esc os painéis da Agenda, de Convênios e do menu Mais no celular. O componente compartilhado agora devolve o foco ao acionador ao fechar pelo teclado e preserva o destino da interação externa. O título recebe foco ao abrir outra tela. Filtros e seleções que atualizam apenas os parâmetros da URL preservam o foco da interação.
- A demonstração foi religada com o volume existente. Passaram seis cenários com a API e o MySQL da demonstração, incluindo a navegação da Recepção, a cobrança prioritária da Dentista e o filtro de Convênios em 320 px com texto em 200%. O regressivo da Agenda passou no computador e no celular. Lint, os 69 testes unitários e os builds foram aprovados.
- O kit apontou zero falhas na Agenda, na fila e na ficha de Convênios. O ensaio confirmou que o primeiro Tab após recarregar a fila chega ao link Pular para o conteúdo e que os botões dos filtros apontam para os diálogos presentes na página. O kit também sinalizou os controles da barra lateral e textos sobre gradiente na Agenda.
- O VLibras carregou o quadro de orientações. A seleção de uma frase pública gerou `POST /translate` e `traducao2.vlibras.gov.br` respondeu HTTP 500 com `Translation Core Unavailable`. O relato autorizado foi aberto no repositório oficial e o aceite da tradução continua pendente. [Relato #14](https://github.com/spbgovbr-vlibras/vlibras-web-browsers/issues/14)
- A equipe da clínica está indisponível para o aceite nesta rodada. O ensaio técnico orienta o teste no equipamento que a equipe usa no dia a dia.
- A correção entrou na `main` do frontend em `f2ad51e`. O GitHub Actions aprovou a validação, os testes com API real e a publicação da imagem para AMD64 e ARM64. [Pipeline do frontend](https://github.com/DentalFlow-SPTECH/frontend/actions/runs/48229024529)

### Validação das imagens publicadas em 09/12/2026

- As imagens do backend `a4cfbc6` e do frontend `f2ad51e` rodaram em um projeto Compose descartável com MySQL fictício e chaves próprias. O Flyway chegou à versão V7 e os quatro cenários do Playwright com API real passaram.
- Após recriar o contêiner da API com a mesma chave JWT e o mesmo volume, a sessão continuou válida e o Painel manteve os R$ 80,00 de perda confirmada da glosa de teste.
- O projeto descartável foi removido. A demonstração em `http://127.0.0.1:5183/` continuou com os mesmos contêineres e respondeu HTTP 200 com a API saudável.

### Situação das pendências em 09/12/2026

- **Aceite da equipe.** A equipe da clínica confirmou os três fluxos do roteiro: Recepção em Agenda e Pacientes, Dentista no Painel de outubro e na cobrança de convênio, e a leitura com texto em 200%. O aceite está fechado.
- **VLibras.** O reteste chamou `POST https://traducao2.vlibras.gov.br/translate` fora do navegador. Frases prontas como "Bom dia" e "Boa tarde" foram traduzidas. Qualquer outro texto, inclusive "Casa", recebeu HTTP 500 (`Translation Core Unavailable`). O defeito está no serviço do governo e atinge também o Connecta Rocinha, que usa o mesmo widget e o mesmo serviço. A pendência fecha quando o serviço voltar e uma orientação do Dental Flow aparecer no avatar. [Relato #14](https://github.com/spbgovbr-vlibras/vlibras-web-browsers/issues/14)
- **VLibras, contraprova de 09/12/2026.** Uma análise externa atribuiu a falha ao iframe do Dental Flow (relato #13 do repositório oficial) e afirmou que o relato #14 não existia. Os dois pontos foram conferidos. O relato #14 existe, aberto em 09/12/2026 pela conta do responsável pelo projeto. A falha não depende de iframe: uma página HTML simples, sem iframe, com o widget oficial 7.12.2 (`vlibras.gov.br/app`) carregado direto, recebeu HTTP 500 em `POST traducao2.vlibras.gov.br/translate` ao traduzir uma frase da página, e o avatar passou a soletrar letra por letra. Um bloqueio de CORS ou CSP não gera HTTP 500, porque o navegador nem chega a entregar a resposta à página. A mesma chamada com cabeçalhos de navegador (`Origin` e `Referer` do gov.br) também recebeu HTTP 500 com `Translation Core Unavailable`, e agora até "Bom dia" falha. A pendência continua no serviço do governo.
- **Implantação.** Adiada. O sistema segue em construção e não será disponibilizado à clínica nesta etapa. Hospedagem, domínio, certificado e credenciais de produção serão definidos quando a implantação for retomada. O ensaio HTTPS acima continua como referência.

## 5. Fase 7 — planejamento de 09/12/2026

Pedidos aprovados nesta data. Cada tela nova passa por prévia em imagem antes do código, conforme `frontend/design/correcoes.md`. Cada entrega fecha com testes, verificação do kit e publicação na `main` do repositório afetado.

| Item | Decisão | Situação |
| --- | --- | --- |
| 7.1 Executável | Um script por sistema, porta fixa 5180, dados da apresentação e restauração | Concluído (infra `fffc7bf`, `9ae1660`) |
| 7.2 Login | Cartão central, campos de 60 px e fundo com objetos claros à deriva | Concluído (frontend) |
| 7.3 Tamanho do texto | Opções 100%, 125% e 150%; correção do menu lateral em 150% | Concluído (frontend e backend) |
| 7.4 Várias clínicas | Dados separados por clínica e visão “Todas” para a proprietária | Implementado e validado |
| 7.5 Área do dentista | Agenda própria, jornada, bloqueios e desempenho | Implementado e validado |
| 7.6 Administração | Perfil técnico separado e aviso de falha de backup no Painel da proprietária | Implementado e validado |

### 7.1 Executável e dados da apresentação

`subir.cmd`, `subir.sh` e `subir.command` instalam ou abrem o Docker, usam o Docker do WSL quando só ele responde, atualizam os repositórios sem alterações locais e montam a API e o site a partir do código irmão. Sem o código, usam as imagens publicadas. `--restaurar-apresentacao` guarda o banco em `infra/backups/` e carrega `infra/docker/db/apresentacao.sql`, com as datas avançadas em semanas inteiras até a semana atual.

Validação: subida e restauração no Windows com build local; Painel de dezembro com R$ 3.372,00 e de novembro com R$ 18.907,00; os três logins entram; avanço de 14 dias testado em transação desfeita, sem troca de dia da semana. `subir.sh` foi conferido com um Docker simulado, porque o WSL da máquina parou de responder; falta o teste em Linux real.

### 7.2 Login

Cartão branco central de até 600 px, título e textos maiores, campos e botão de 60 px. O fundo traz esferas, um anel e um dente em tons claros de sálvia e areia, que se movem devagar em linha quase reta e mudam de direção aos poucos, sem trajeto repetido. Objetos distantes ficam desfocados. O movimento para quando a pessoa pede menos movimento no sistema e não existe no celular nem no alto contraste. A camada é decorativa (`aria-hidden`) e não recebe cliques. [Prévia](previas_login_e_tamanho_do_texto/login_9_opcao_b_deriva.gif)

Feito: `login_backdrop.jsx` e o modelo puro `drift.js` com testes de unidade. O verificador do kit não encontrou falhas; restam dois avisos aceitos (foco inicial no campo Usuário e cartão central ocupando 42% da largura, que é a opção aprovada). O cartão central deixou o botão Entrar no meio da tela e revelou um defeito na busca de procedimento: a lista destacava a opção que aparecia sob o mouse parado, e Seta para baixo e Enter escolhiam o item errado. A lista passou a reagir só ao movimento real do mouse.

### 7.3 Tamanho do texto

A opção do sistema aumenta a fonte sem mudar a largura da tela, então acima de 150% os textos não cabem no layout de computador. O zoom do navegador em 200% troca para o layout de celular e não quebra. [Comparação](previas_login_e_tamanho_do_texto/texto_200_pacientes_sistema.png)

- Opções 100%, 125% e 150%. Valores salvos acima de 150% passam a 150% (migração Flyway e validação da API).
- O menu lateral não quebra "Atendimento" em 150%.
- A tela de configurações explica que, para mais de 150%, o zoom do navegador (Ctrl e +) mantém a tela organizada.

Feito: migração `V8__limite_tamanho_texto.sql`, `@Max(150)` na API com teste de integração para 175%, limite e orientação na tela de configurações e menu lateral com largura `max(248px, 14rem)`. [Menu em 150%](previas_login_e_tamanho_do_texto/texto_150_menu_corrigido.png)

### 7.4 Várias clínicas

[Prévia: Painel com todas as clínicas](previas_fase_7/clinicas_painel_todas.png)


- Cada clínica tem pacientes, agenda, mapa do dia, estoque e convênios próprios, como hoje.
- Uma pessoa pode ter acesso a mais de uma clínica (nova tabela de vínculo pessoa–clínica). A dona cadastra clínicas e escolhe quem acessa cada uma.
- Quem tem mais de uma clínica vê um seletor no topo do menu: "Todas as clínicas", "Clínica 1", "Clínica 2". Quem tem uma só não vê nada novo.
- "Todas" vale para o Painel e para Convênios, com totais somados e uma tabela por clínica. Agenda, Pacientes, Mapa do dia e Estoque pedem uma clínica escolhida.
- A API passa a receber a clínica escolhida e confere se a pessoa tem acesso a ela em toda consulta e gravação.

### 7.5 Área do dentista

Prévias: [Agenda](previas_fase_7/dentista_agenda.png), [Horários](previas_fase_7/dentista_horarios.png), [Desempenho](previas_fase_7/dentista_desempenho.png)


Página de cada dentista, a partir de Clínica → Dentistas, com três abas:

- **Agenda:** a semana do dentista, com consultas, horários livres e bloqueios.
- **Horários:** jornada por dia da semana (início, intervalo e fim) e bloqueios com período e motivo (folga, férias, curso). A Agenda e a API recusam consulta fora da jornada ou dentro de um bloqueio.
- **Desempenho:** atendimentos, faturamento, ticket médio, faltas, cancelamentos e pacientes novos mês a mês, com comparação ao mês anterior.

A dona vê todos os dentistas. A pessoa com perfil Dentista vê a própria página em "Minha agenda". A recepção vê Agenda e Horários, sem Desempenho.

### 7.6 Administração do sistema

Prévias: [Visão geral](previas_fase_7/admin_visao_geral.png), [aviso para a dona](previas_fase_7/dona_aviso_backup.png)


Área separada, só para o novo perfil "Administrador do sistema" (equipe técnica). Não aparece no menu da dona, da recepção nem dos dentistas.

- **Saúde:** API e banco no ar, versão em execução, tamanho do banco e espaço livre.
- **Backups:** cópia automática diária às 3h por um serviço no Compose, com retenção de 7 diárias e 4 semanais; lista, download e restauração com confirmação.
- **Desempenho:** tempo médio e tempo dos 5% mais lentos por rota, quantidade de erros, nas últimas 24 horas e 7 dias.
- **Erros recentes:** data, rota, código e mensagem, sem dados de pacientes.
- **Auditoria:** quem criou, alterou ou removeu cada registro, com filtro por pessoa e período.
- **Sessões:** sessões abertas por pessoa, com opção de encerrar.

A dona recebe apenas um aviso nas pendências do Painel quando a cópia de segurança do dia anterior não foi feita. Ficam fora: alertas por e-mail, monitoramento externo e rastreio detalhado de acessos.

### Ordem de execução

1. 7.2 e 7.3, já aprovados.
2. Prévias de 7.4, 7.5 e 7.6 para aprovação.
3. Backend e frontend de 7.5, depois 7.4 e por fim 7.6, cada um com migração Flyway, testes unitários e de integração com MySQL, E2E com a API real, verificação do kit e publicação na `main`.

### Regras aplicadas na implementação

- **Área do dentista.** V9 grava os intervalos da semana e os bloqueios por profissional. Sem jornada cadastrada, a agenda continua aberta nos dias livres. O sistema recusa novos horários dentro de bloqueios ou fora da jornada e informa quais consultas precisam ser remarcadas antes de trocar horários. Desempenho usa os atendimentos lançados nos mapas e compara com o mês anterior.
- **Várias clínicas.** V10 cria os vínculos adicionais. A clínica original continua como padrão. O primeiro dentista ativo de cada clínica existente inicia como proprietário. A seleção fica na memória da aba. A API verifica o vínculo quando recebe `X-Clinic-Id`. A visão “Todas as clínicas” consolida as unidades administradas pela proprietária. Operações da agenda, dos cadastros e do estoque pedem uma unidade.
- **Administração.** V11 permite conta `ADMIN` sem vínculo com clínica e guarda as métricas dos últimos sete dias. O serviço Compose gera a cópia diária, retém também as semanais e permite restaurar uma cópia do mesmo esquema Flyway. A restauração guarda uma cópia do estado atual, pausa as rotas clínicas durante a aplicação e encerra as sessões depois de concluir.

### Validação técnica e UAT da Fase 7

Em 09/12/2026, a execução técnica aprovou 22 dos 23 cenários em ambiente fictício. O cenário de tradução segue bloqueado pelo HTTP 500 registrado na contraprova do VLibras. O aceite com a equipe da clínica e a verificação com leitor de tela permanecem em aberto. [Planilha UAT](../../1_SPC/d_quality/dental_flow_ap_clinic_SPC_uat.xlsx) · [Resultados e capturas](../../1_SPC/d_quality/evidencias_uat/resultado.md)

| Validação | Testes aprovados | Linhas | Ramos |
|---|---:|---:|---:|
| Backend com JaCoCo | 140, incluindo 17 com MySQL 8.4 | 93,40% | 80,98% |
| Frontend unitário | 74 | 58,43% | 44,18% |
| Frontend com unitários e ponta a ponta com API simulada | 74 unitários e 107 ponta a ponta | 85,99% | 73,39% |
| Ponta a ponta com API e MySQL | 7 | — | — |

A restauração no Compose isolado confirmou a integridade da cópia, a preservação dos acentos, a cópia anterior à aplicação e a invalidação das sessões. O verificador de interface cobriu cinco telas em quatro larguras, com zero violações detectadas pelo axe. [Resultados detalhados](../../1_SPC/d_quality/evidencias_uat/resultado.md)

### Fechamento das pendências em 09/12/2026

| Pendência | Situação |
| --- | --- |
| `subir.sh` em Linux real | Concluída. Ubuntu no WSL2 com Docker 29.8.2, em clone isolado (`DENTALFLOW_PROJETO=dentalflow-linux`, porta 5190): subida saudável, restauração com cópia anterior em `backups/`, os três logins aceitos e Painel com R$ 3.372,00 em dezembro e R$ 18.907,00 em novembro. A cópia de teste foi removida no fim. |
| Avisos | Movidos para o canto superior direito, porque no rodapé cobriam Remarcar, Faltou e Cancelar. [Captura](previas_fase_7/aviso_topo_direito_computador.png) |
| Instalação como aplicativo (PWA) | Concluída. Manifesto, ícones de 192 e 512 px (inclusive o adaptável do Android) e service worker que guarda só a tela e o código com hash. Respostas da API, dados de pacientes e a página do VLibras nunca ficam no aparelho. O Chromium não apontou erros de instalação no build servido pelo nginx. |
| Leitor de tela nas telas novas | Verificação automatizada concluída: seis telas, em 1440 px e 375 px, sem violações do axe, com título de nível 1 e todos os controles nomeados. A árvore anunciada está em `1_SPC/d_quality/evidencias_uat/arvore_acessibilidade/`. O teste com uma pessoa usando leitor de tela continua com a equipe. |
| VLibras | Continua bloqueado pelo serviço do governo: o reteste das 15:07 recebeu HTTP 500 até para "Bom dia". O relato #14 segue sem resposta. |
| Aceite da equipe da clínica | Depende da equipe. A planilha UAT ganhou as colunas amarelas J e K para o resultado e o comentário de cada cenário. |
| Implantação | Adiada por decisão do responsável. |

## 6. Painel, Financeiro e vídeo do fluxo principal — 09/12/2026

### Painel dividido em duas telas

O usuário achou o Painel carregado demais e aprovou a opção A das prévias. [Prévias e capturas finais](previas_painel/)

- **Início.** A faixa **Para resolver** reúne o que pede ação hoje: materiais para repor, mapas por fechar, cobranças de convênio, pacientes para retorno e falha da cópia de segurança. Cada item respeita as permissões da conta e não aparece em "Todas as clínicas". No celular, a faixa se recolhe.
- **Painel** (atendimentos, pacientes e equipe). Mostra uma frase com o mês e três números comparados ao mês anterior: atendimentos, pacientes novos e faltas ou desmarcações. Também tem atendimentos por dentista, um mapa de calor de dia da semana × horário com os atendimentos concluídos e os procedimentos mais feitos. A lista de retorno tem atalho para o WhatsApp.
- **Financeiro** (nova rota `/financeiro`, mesma permissão do Painel). Mostra o extrato do mês, com recebido, taxas de cartão, despesas e vales e saldo, e a tendência dos últimos seis meses com dados, com tabela alternativa. Inclui o recebido por dentista e uma linha de convênios para quem pode consultar Convênios.

O Painel só mostra dados que a API já fornece. Não há metas, satisfação nem indicadores sem fonte. O mapa de calor lê `GET /appointment` do mês. Os outros blocos usam `GET /dashboard/overview`, `GET /dashboard/recall` e `GET /insurance-claims/summary`. A API não mudou.

### Vídeo do fluxo principal

Para a apresentação, o teste `frontend/test/e2e/fluxo_principal.spec.js` cobre o fluxo principal com API simulada:

1. A Recepção (Carla) cadastra uma paciente com CEP preenchido pelo ViaCEP simulado.
2. A Recepção agenda a consulta e a confirma.
3. A Dentista (Dra. Ana) inicia e conclui o atendimento.

Ao fim de cada etapa, o teste confere a situação gravada.

Na suíte comum, o teste leva cerca de 10 s. Com `VIDEO_DEMO=1`, ele grava em ritmo de apresentação. Uma legenda mostra a persona, o passo e a marca "Teste automatizado · Playwright", e um anel amarelo destaca o próximo clique. O vídeo fecha com a logo sobre o verde do sistema.

`npm run video:fluxo` grava o teste e converte o vídeo para MP4 H.264 com o Edge. A versão entregue tem cerca de 36 s, em 1280 × 720. [Vídeo](video_fluxo_principal/fluxo_principal_teste_automatizado.mp4)

### Validação

| Verificação | Resultado |
| --- | --- |
| `npm run check` | Lint sem erros, 84 testes unitários aprovados, build aprovado |
| `npm run coverage` | 118 testes ponta a ponta aprovados, 26 ignorados por projeto ou ambiente, 85,34% das linhas e 73,54% dos ramos |
| Fluxo principal em paralelo | `fluxo_principal.spec.js` aprovado 8 vezes seguidas com 4 workers |
| Telas | axe sem violações no Início, Painel e Financeiro, em 1440 px e 375 px. Sem rolagem lateral em 320 px com texto em 200% |

A validação foi local, com API simulada e o Edge. Não houve teste com pessoas da clínica nas telas novas.

### Administração: Suporte e Cópias de segurança

O usuário aprovou as prévias ("Aprovo, implemente") e os dois itens foram implementados:

- **Suporte.**
  - A conta da clínica abre um pedido em "Preciso de ajuda", no menu da conta.
  - O pedido leva sozinho:
    - o nome fixo da tela, tirado da rota e não do título, que pode ter o nome de um paciente;
    - a versão;
    - o navegador;
    - o último erro da API (código, método e rota, sem parâmetros).
  - O texto com CPF é recusado na tela e na API.
  - O administrador vê a fila por situação (aberto, em andamento, aguardando a clínica e resolvido), responde e encerra.
  - A resposta aparece como aviso no Início e no menu da conta.
  - Backend: Flyway V12 (`suporte_pedido` e `suporte_mensagem`), `/support/tickets` e `/system/support`, com respostas e encerramentos na auditoria.
- **Cópias de segurança.**
  - Uma aba própria permite escolher o horário da cópia diária, o dia e o horário do ensaio e quantas cópias diárias e semanais guardar.
  - O ensaio de restauração roda toda semana ou pelo botão "Ensaiar agora". Ele:
    1. restaura a cópia mais nova no banco separado `dentalFlowEnsaio`;
    2. confere o número de registros de cada tabela com o arquivo;
    3. apaga o banco de ensaio.
  - O serviço grava cada cópia, ensaio e restauração em `events.log`; a aba mostra esse histórico, com o motivo das falhas.
  - O aviso de cópia fora do servidor continua enquanto não houver uma.

Telas implementadas: [Suporte](previas_admin/final_admin_1_suporte.png), [Preciso de ajuda](previas_admin/final_admin_2_preciso_de_ajuda.png), [Preciso de ajuda no celular](previas_admin/final_admin_4_preciso_de_ajuda_celular.png) e [Cópias de segurança](previas_admin/final_admin_3_copias_de_seguranca.png). As [prévias aprovadas](previas_admin/previa_admin_1_suporte.png) ficam na mesma pasta.

Diferenças em relação às prévias:

- O formulário de agenda ocupa a largura toda, com o histórico embaixo, para os cinco campos caberem numa linha no desktop.
- Em telas estreitas, a tabela do histórico vira um registro por bloco.

| Verificação | Resultado |
| --- | --- |
| Backend `verify` | 146 testes aprovados, incluindo o fluxo de suporte contra MySQL 8.4 real. Cobertura de 93,47% das linhas e 81,35% dos ramos |
| `npm run check` | Lint sem erros, 92 testes unitários e build aprovados |
| `npm run coverage` | 122 testes ponta a ponta aprovados e 26 ignorados por projeto ou ambiente. Cobertura de 85,01% das linhas e 74,06% dos ramos |
| Specs afetadas, depois dos últimos ajustes | `support`, `phase7` e `phase7_a11y`: 16 aprovados no desktop e em 375 px |
| Ensaio real na demonstração local | O pedido feito pela API foi atendido pelo serviço: 24 tabelas e 2.419 registros conferidos em 17 s. A cópia feita antes da V12 foi recusada com o motivo "o esquema mudou depois da cópia" |
| Telas | Verificador do kit sem falhas em Suporte e Cópias de segurança. Sem rolagem lateral em 320 px com texto em 200%. axe sem violações no painel de ajuda e nas abas |

O verificador também apontou que o botão Fechar dos painéis laterais tinha só o ícone ×. Depois de aprovar as [prévias](previas_fechar/previa_fechar_1_consulta_computador.png) ("Aprovo, aplique"), o botão passou a ser uma pílula com ícone e a palavra "Fechar" em todos os painéis:

- consulta;
- Para resolver;
- Convênios;
- Estoque;
- área do dentista;
- Preciso de ajuda;
- menu do celular.

Com texto ampliado, o botão desce para a linha abaixo do título. Capturas: [computador](previas_fechar/final_fechar_1_consulta_computador.png), [celular](previas_fechar/final_fechar_2_consulta_celular.png) e [320 px com texto em 200%](previas_fechar/final_fechar_3_consulta_320px_texto_200.png).

Validação:

- `npm run check` aprovado;
- 122 testes ponta a ponta aprovados, com 85% das linhas cobertas;
- 40 testes das telas com painéis aprovados de novo depois do ajuste do cabeçalho;
- o verificador deixou de apontar o controle só com ícone.

Seguem dois apontamentos que não são falhas da tela real:

- a guarda de foco do Radix, que só aparece na cópia estática;
- o painel cobrindo a tela em 320×256, que é a própria folha aberta.

As capturas mostraram que, em 320 px com texto em 200%, a linha WhatsApp, Ligar e Ficha da consulta não quebrava e o botão Ficha saía da tela. O usuário aprovou as [prévias](previas_acoes_consulta/previa_acoes_4_320px_texto_200.png) ("Aprovo, aplique") e a correção foi aplicada:

- Os três botões dividem a largura igualmente.
- Quando falta espaço, eles quebram linha:
  - com texto em 150%, o botão Ficha desce e ocupa a linha toda;
  - em 320 px com texto em 200%, os três ficam um abaixo do outro.
- O botão Ligar passou a ter 44 px de altura, como os outros dois.
- A correção vale para o painel da consulta e para o cartão lateral do Início.

Capturas: [celular com texto em 150%](previas_acoes_consulta/final_acoes_1_celular_texto_150.png), [320 px com texto em 200%](previas_acoes_consulta/final_acoes_2_320px_texto_200.png) e [Início com texto em 200%](previas_acoes_consulta/final_acoes_3_inicio_texto_200.png).

Validação:

- `npm run check` aprovado.
- 122 testes ponta a ponta aprovados.
- 85,01% das linhas cobertas.
- Nenhum botão cortado nos quatro tamanhos conferidos.

Não houve teste com pessoas da clínica nem com a equipe técnica nas telas de Suporte, Cópias de segurança e nos ajustes dos painéis.

Na Administração, ficam para depois:

- saúde de filas e integrações;
- manutenção agendada;
- logs completos.

O sistema ainda não tem filas nem integrações externas além do ViaCEP e do VLibras. Hoje, os erros recentes e as métricas por rota já cobrem o diagnóstico.
