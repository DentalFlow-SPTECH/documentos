# Validação da Fase 7 — Dental Flow

Execução em 09/12/2026 no Windows com Edge, API Spring Boot, nginx e MySQL 8.4. Os testes de integração usaram bases descartáveis com dados fictícios. A [planilha UAT](../dental_flow_ap_clinic_SPC_uat.xlsx) registra 22 cenários aprovados na execução técnica e um bloqueado.

## Testes automatizados

| Suíte | Execução | Resultado |
|---|---|---|
| Backend | Maven com JaCoCo e 17 testes de integração MySQL por Testcontainers | 140 aprovados, 93,40% das linhas e 80,98% dos ramos. Limites de 90% e 80% atingidos. |
| Frontend unitário | `npm run coverage:unit` | 74 aprovados, 58,43% das linhas e 44,18% dos ramos. Limite de 50% das linhas atingido. |
| Frontend combinado | `npm run coverage`, com unitários e Playwright em desktop e celular | 107 testes Playwright aprovados, com 23 pulos previstos para cenários da API real ou de outra largura. Cobertura de 85,99% das linhas e 73,39% dos ramos. Limite de 80% das linhas atingido. |
| Ponta a ponta com API e MySQL | `test/e2e/real_api.spec.js` e `test/e2e/phase7_real.spec.js` | 7 aprovados, incluindo jornada do paciente, preferências, glosa parcial, área do dentista, várias clínicas e administração. |
| Build frontend | `npm run check` e `npm run build:pages` | Lint, unitários e ambos os builds aprovados. O Vite avisou sobre um chunk acima de 500 kB. |

Os relatórios de cobertura ficam em `backend/api/target/site/jacoco/index.html`, `frontend/coverage/index.html` e `frontend/coverage/unitarios/index.html` após a execução.

## Cópia e restauração

- O serviço gerou a cópia diária no esquema Flyway V11. O arquivo baixado tinha 38.020 bytes, passou na leitura gzip e tinha o mesmo SHA-256 da cópia do serviço. O download sem sessão recebeu HTTP 401.
- A solicitação sem a palavra de confirmação recebeu HTTP 422. Com `RESTAURAR`, a API recebeu a solicitação com HTTP 202 e a aplicação terminou em `SUCCEEDED`.
- A clínica criada depois da cópia deixou de estar acessível com o vínculo anterior. Os nomes “Clínica Sorriso Centro” e “Administração do sistema” mantiveram os acentos. A cópia de segurança prévia apareceu na lista e os tokens anteriores receberam HTTP 401.

## Acessibilidade

O verificador do kit percorreu Agenda do dentista, Horários, Desempenho, Gestão de clínicas e Administração em 1440, 768, 375 e 320 px. A execução registrou zero falhas e o axe não apontou violações nessas telas. O roteiro com leitor de tela e o aceite com a equipe da clínica permanecem pendentes.

O caso de tradução do VLibras segue bloqueado no registro de 09/12/2026. Numa página simples com o widget oficial, o serviço de tradução respondeu HTTP 500. [Contraprova registrada no plano](../../../0_Context/c_delivery/dental_flow_ap_clinic_SPC_improvement_plan.md#validação-das-imagens-publicadas-em-09122026) · [Relato #14](https://github.com/spbgovbr-vlibras/vlibras-web-browsers/issues/14)

## Rodada complementar (UAT-24 a UAT-27)

- **E11 — avisos no topo.** Capturas `../../../0_Context/c_delivery/previas_fase_7/aviso_topo_direito_computador.png` e `aviso_topo_direito_celular.png`. `npx playwright test agenda access quality layout`: 41 aprovados, 5 ignorados previstos.
- **E12 — PWA.** `TEST_BASE_URL=http://localhost:5180/ npx playwright test pwa.spec.js`: 2 aprovados (Edge desktop e celular). `Page.getInstallabilityErrors` no Chromium 1248 com perfil persistente: lista vazia. `test/unit/service_worker.test.js`: 4 aprovados, incluindo a recusa de rotas da API, do VLibras, de outros domínios e de envios.
- **E13 — Linux.** Clone dos três repositórios em `~/df_linux_test` no Ubuntu (WSL2, kernel 6.6, Docker 29.8.2). `DENTALFLOW_PROJETO=dentalflow-linux DB_PORT=3320 ./subir.sh --porta 5190` e depois `--restaurar-apresentacao`: pilha saudável, cópia `antes_de_restaurar_20261209_150605.sql`, logins de ana, carla e marina aceitos e Painel com R$ 3.372,00 (dezembro) e R$ 18.907,00 (novembro). `parar.sh` com o mesmo nome parou a cópia.
- **E14 — árvore de acessibilidade.** `EVIDENCE_DIR=… npx playwright test phase7_a11y.spec.js`: 6 aprovados (três cenários em 1440 px e 375 px), sem violações do axe e sem controle sem nome. Árvores em `arvore_acessibilidade/`. Não substitui o teste com uma pessoa usando leitor de tela.
- **E10 — VLibras.** Reteste em 09/12/2026 às 15:07: HTTP 500 (`Translation Core Unavailable`) para "Bom dia", "Casa" e "A consulta foi confirmada".

## Capturas

- [Horários do dentista com bloqueio salvo](uat_dentista_horarios.png)
- [Desempenho mensal do dentista](uat_dentista_desempenho.png)
- [Painel consolidado com duas clínicas](uat_clinicas_painel.png)
- [Administração do sistema após a restauração](uat_admin_visao_geral.png)
