# Entrega e execução dos containers

## Decisão e arquitetura

Em 12/11/2026 foi definida a publicação independente de backend e frontend pelo GitHub Actions no Docker Hub público: `jorglcs/dentalflow-backend` e `jorglcs/dentalflow-frontend`. Cada imagem recebe `latest` e `sha-<commit completo>`, para Linux amd64 e arm64. Pull requests validam sem publicar; pushes na main e execução manual na main publicam após as verificações. As credenciais ficam nos secrets `DOCKERHUB_USERNAME` e `DOCKERHUB_TOKEN`; sua configuração foi informada pelo usuário, sem inspeção dos valores.

O frontend compila com Vite e é servido por nginx. O proxy `/dentalflow-api/` encaminha ao serviço backend na porta 8080, mantendo mesma origem. O backend usa Java 21. Nenhum contrato funcional da API muda.

## Execução pela infra

Após a primeira publicação bem-sucedida:

```bash
git clone https://github.com/DentalFlow-SPTECH/infra.git
cd infra
docker compose up
```

Acesse `http://localhost:5180`. Docker com Compose e internet são os requisitos locais; Java e Node não precisam estar instalados. Use `docker compose up -d` para executar em segundo plano. O Compose baixa as imagens das aplicações novamente a cada subida, sem compilar ou clonar os outros repositórios. Consulte o README da infra para variáveis de portas e tags. A configuração padrão é de demonstração, não de produção.

## Banco, persistência e atualização

O serviço db usa MySQL 8.4 oficial, com o SQL versionado em `infra/docker/db/dentalflow.sql` montado somente para leitura em `/docker-entrypoint-initdb.d/`. Esse arquivo contém esquema, view e dados fictícios. A importação acontece apenas em volume vazio. O projeto `dentalflow` e o volume `db_data` são preservados para reutilizar instalações existentes. A API mantém `ddl-auto=none` por compatibilidade com a view atual.

Parar ou recriar containers preserva os dados. Reset explícito apaga o volume e reaplica a demonstração. Atualizar imagens ou SQL não migra bancos existentes: mudanças futuras de esquema exigirão procedimento de migração próprio. As duas aplicações publicam independentemente; alterações incompatíveis precisam ser coordenadas. Tags SHA permitem selecionar versões anteriores de aplicação, mas não desfazem alterações de dados.

## Verificação e estado de entrega

Código e documentação preparados localmente; publicação, instalação completa, persistência e rollback ainda precisam de verificação após a primeira publicação. Não há Docker disponível no PATH deste ambiente, portanto não é possível afirmar execução de `docker compose config`, build de imagem ou subida dos containers aqui. A ausência de publicação não deve ser confundida com falha das imagens.

Verificações locais em 12/11/2026: análise sintática dos dois workflows e do Compose aprovada com js-yaml; `bash -n` dos scripts Linux, `sh -n api/mvnw` e `git diff --check` aprovados. O Maven `verify` foi tentado, mas Java/JAVA_HOME não está disponível neste ambiente. PowerShell também não está disponível para execução dos scripts Windows. A análise YAML não substitui a validação semântica por `docker compose config`. O workflow verifica testes e cobertura do backend e lint, unitários, build e E2E com API simulada do frontend antes da publicação.

Frontend: `npm ci`, `npm run check` (lint, unitários e build) e `npm run build:pages` aprovados. Build apresenta aviso de bundle acima de 500 kB. A suíte E2E foi tentada, mas o Microsoft Edge esperado em `/opt/microsoft/msedge/msedge` não está instalado; não há aprovação E2E nesta entrega. O workflow instala esse navegador com suas dependências antes de executar a suíte.
