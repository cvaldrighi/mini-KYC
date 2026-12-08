## Why

Hoje cada checagem já decide o destino da verificação (`REJECT` ou `REVIEW`) e o pipeline para na
primeira que não passa. Com isso, o resultado mostra só um problema por vez e a regra de negócio
("resolução baixa reprova", "edição vai para revisão") fica espalhada dentro de cada checagem.
Plataformas de KYC costumam separar as duas coisas: cada regra só diz se é válida ou inválida
(`VALID`/`INVALID`), e uma configuração à parte decide o que fazer com isso.
Essa separação é a base para as próximas evoluções (revisão manual, base de suspeitos, score).

## What Changes

- As checagens passam a devolver só um **sinal**: `VALID`, ou `INVALID` com motivo e valores medidos.
  Elas deixam de decidir se o documento é reprovado ou vai para revisão.
- Uma **política de decisão** declarativa e versionada (`policyVersion`) associa cada motivo a uma
  ação (`REJECT` ou `REVIEW`) e calcula o status final: qualquer `REJECT` reprova; senão, qualquer
  `REVIEW` manda para revisão; senão, aprova.
- O pipeline **deixa de parar na primeira falha**. Só as checagens **bloqueantes** (tamanho e tipo
  real, sem as quais não dá para analisar o arquivo) interrompem a execução. Resolução, duplicidade
  e sinal de edição rodam sempre que o arquivo é analisável.
- Um erro inesperado numa checagem não bloqueante vira um sinal `INVALID` com `PROCESSING_ERROR`
  e as outras checagens continuam.
- O `reason` da verificação continua existindo como **motivo principal** (o primeiro `REJECT` na
  ordem do pipeline, senão o primeiro `REVIEW`). Os demais motivos ficam nos itens de `checks`.
- O formato gravado em `checks` (`outcome` igual a `PASS`, `REJECT` ou `REVIEW`) é mantido: o
  `outcome` passa a ser a ação que a política atribuiu ao sinal. Registros antigos continuam válidos
  e a API não muda de formato.
- O frontend (painel de detalhe e modo mock) passa a mostrar mais de uma checagem com problema
  na mesma verificação.

### Fora do escopo

- Score de risco numérico ou pesos por regra. A política só tem duas ações; um score pode vir depois,
  em cima dos mesmos sinais.
- Várias políticas ao mesmo tempo, política por cliente ou edição da política pela interface ou
  por variável de ambiente. A política é código, revisado em PR.
- Novas checagens (hash perceptual, liveness de documento, IA) e revisão manual.
- Mudança no formato da API de listagem ou migração dos registros já gravados.

## Capabilities

### New Capabilities

Nenhuma. A política de decisão faz parte do processamento de documentos.

### Modified Capabilities

- `document-processing`: o requisito "Pipeline de checagens" passa a separar sinal e decisão e a
  parar só em checagens bloqueantes; "Registro das checagens" passa a registrar todas as checagens
  executadas e a versão da política; novos requisitos "Política de decisão" e "Cálculo do status".
- `web-app`: o requisito "Detalhe da verificação" passa a cobrir mais de uma checagem com problema.

## Impact

- Backend: `backend/src/checks` (tipos, pipeline e as cinco checagens), um módulo novo para a
  política, `backend/src/domain/verification.ts`, o handler `process-document` e os testes.
- Frontend: `ChecksTimeline`, painel de detalhe e `mockApi`, com testes; tipos de domínio
  espelhados (o campo `policyVersion` é opcional).
- Documentação: README (tabela de checagens e decisões) e uma consulta nova em
  `docs/logs-insights.md`.
- Sem mudança de infraestrutura nem de custo.
