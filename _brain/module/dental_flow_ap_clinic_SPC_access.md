---
kind: module
module: access
---
# Acesso e sessão

Na implementação de 08/12/2026, a entrada usa JWT de 15 minutos e renovação por cookie HttpOnly e SameSite=Strict. A senha fica no formulário apenas durante o uso. A API confere o vínculo do token de acesso com a sessão em cada requisição. A inatividade de 30 minutos encerra a sessão.

Dentista pode listar, criar, editar, desativar, reativar e ajustar as permissões dos outros usuários da própria clínica. A alteração do perfil ou das permissões e a desativação encerram sessões. Cada usuário pode trocar a própria senha em Configurações da conta, na seção Segurança. O navegador recebe uma nova sessão ao concluir a troca. A recuperação de senha depende do responsável pelo acesso.

O computador tem Início fixo e grupos Atendimento e Gestão com expansão independente. É possível recolher a barra lateral para mostrar os ícones. O celular usa abas. As regras de acesso continuam aplicadas pela API.

Os painéis da Agenda, de Convênios e do menu Mais devolvem o foco ao acionador ao fechar com Esc. Navegar para outra tela leva o foco ao título. Alterar os parâmetros da tela, como a consulta selecionada, preserva o foco do controle em uso.

Desde a revisão de 10/12/2026, Acessos da clínica volta para Clínica conforme a permissão de consulta, ou para Hoje. Configurações volta à tela de origem com os parâmetros do endereço. O acesso direto usa a entrada do perfil. A troca de senha retorna à seção que a abriu, com Configurações como destino em acesso direto. O Playwright verificou esses caminhos e a confirmação de descarte no Edge em computador e celular emulado com API simulada.

A opção verde-petróleo é a sidebar do tema claro. Os grupos Atendimento e Gestão aparecem quando a conta tem destinos permitidos. O perfil inicial da Recepção dá acesso a Agenda e Pacientes e permite consultar os catálogos usados no agendamento. Um dentista pode liberar áreas adicionais ou restringir ações na matriz individual. Em Acessos da clínica, as colunas Usuário, Perfil e Situação têm filtros antes da paginação.

`GET` e `PUT /user/{id}/permissions` leem e gravam a seleção. O Flyway V6 guarda concessões e retiradas na tabela `permissao_usuario`. A API verifica as dependências entre ações, autoriza os endpoints com as permissões efetivas e devolve `permissions` no login, na renovação e em `/auth/me`. Mapa do dia requer vínculo com dentista. A gestão de acessos exige perfil Dentista.

Em Convênios, a matriz separa consulta, registro e atualização. A Recepção começa com essas permissões desativadas e pode receber apenas consulta. Consultar Convênios controla a presença da fila e do bloco de cobranças no Painel para quem também pode abrir o Painel.

Em Configurações da conta, o usuário pode ampliar o texto de 100% a 150%, escolher Claro, Escuro ou Alto contraste e ativar o VLibras. A API lê e grava as preferências com `GET /auth/preferences` e `PUT /auth/preferences`, pelo usuário do token. V5 cria a tabela e V8 aplica o limite de 150%. O widget recebe as orientações fixas da área atual em um quadro isolado do restante da aplicação.

O ensaio local com nginx e certificado de teste confirmou o redirecionamento para HTTPS, HSTS na borda e a rotação do cookie `Secure`, `HttpOnly` e `SameSite=Strict`. O reteste de Convênios acionou o serviço oficial de tradução do VLibras, que respondeu HTTP 500. O plano reúne os resultados e o roteiro de aceite com a clínica.

No ensaio com as imagens publicadas, a sessão continuou válida depois de recriar o contêiner da API com a mesma chave JWT e o mesmo banco MySQL.

A auditoria grava eventos de sessão e alterações nos cadastros da clínica. Os registros identificam a ação, a pessoa que a executou e o registro afetado. Dados enviados nos formulários ficam fora do evento de auditoria.

Na Fase 7, V10 acrescenta acessos adicionais por clínica. O `X-Clinic-Id` é validado por requisição e seleciona o vínculo e o dentista da unidade. O perfil técnico `ADMIN` usa área isolada e não recebe permissões da clínica. [Plano da Fase 7](../../0_Context/c_delivery/dental_flow_ap_clinic_SPC_improvement_plan.md#74-várias-clínicas).

## Código e testes

`frontend/src/feature/auth/`, `frontend/src/feature/account/` e `frontend/src/feature/clinic/`. Backend em `AuthController`, `AccountPreferencesController`, `UserController` e `SecurityConfig`. As suítes `AuthServiceTest`, `SecurityEndpointsTest`, `MySqlIntegrationTest`, `access.spec.js` e `account_settings.spec.js` cobrem sessão, isolamento da conta e interface.

[Plano de melhorias](../../0_Context/c_delivery/dental_flow_ap_clinic_SPC_improvement_plan.md) · [Decisões de arquitetura](../../1_SPC/b_technical/dental_flow_ap_clinic_SPC_frontend_architecture.md)
