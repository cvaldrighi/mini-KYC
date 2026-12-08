## MODIFIED Requirements

### Requirement: Pipeline de checagens
O sistema SHALL executar as checagens em ordem fixa (tamanho, tipo real, resolução, duplicidade, sinal de edição). Cada checagem SHALL implementar a interface `VerificationCheck` e devolver apenas um sinal: `VALID`, ou `INVALID` com motivo e, quando houver, os valores medidos. As checagens de tamanho e de tipo real SHALL ser bloqueantes: quando devolvem `INVALID`, as checagens seguintes não são executadas. As demais SHALL ser executadas mesmo que uma checagem anterior tenha devolvido `INVALID`. O status final SHALL ser calculado pela política de decisão a partir dos sinais.

#### Scenario: Todas as checagens passam
- **WHEN** o documento é `VALID` em todas as checagens
- **THEN** a verificação fica `APPROVED`

#### Scenario: Checagem reprova
- **WHEN** a checagem de tipo real devolve `INVALID` com `INVALID_FILE_TYPE`
- **THEN** a verificação fica `REJECTED` com `reason` igual a `INVALID_FILE_TYPE`
- **AND** resolução, duplicidade e sinal de edição não são executadas

#### Scenario: Checagem não bloqueante inválida
- **WHEN** a checagem de resolução devolve `INVALID` com `LOW_RESOLUTION`
- **THEN** duplicidade e sinal de edição também são executadas
- **AND** a verificação fica `REJECTED` com `reason` igual a `LOW_RESOLUTION`

#### Scenario: Checagem pede revisão
- **WHEN** a checagem de sinal de edição devolve `INVALID` com `SUSPECTED_EDIT` e as demais devolvem `VALID`
- **THEN** a verificação fica `MANUAL_REVIEW` com `reason` igual a `SUSPECTED_EDIT`

#### Scenario: Vários sinais inválidos
- **WHEN** a imagem tem resolução baixa e o EXIF indica um editor de imagem
- **THEN** a verificação fica `REJECTED` com `reason` igual a `LOW_RESOLUTION`
- **AND** `checks` registra resolução com `outcome` `REJECT` e sinal de edição com `outcome` `REVIEW` e `reason` `SUSPECTED_EDIT`

#### Scenario: Falha inesperada
- **WHEN** a checagem de sinal de edição lança um erro inesperado ao analisar o conteúdo do documento
- **THEN** essa checagem é registrada com `outcome` `REVIEW` e `reason` `PROCESSING_ERROR`, e o erro é registrado em log de nível `ERROR`
- **AND** as outras checagens são executadas normalmente e a verificação fica, no mínimo, `MANUAL_REVIEW`

#### Scenario: Falha inesperada numa checagem bloqueante
- **WHEN** a checagem de tipo real lança um erro inesperado ao analisar o conteúdo do documento
- **THEN** a verificação fica `MANUAL_REVIEW` com `reason` igual a `PROCESSING_ERROR`, o erro é registrado em log de nível `ERROR` e as checagens seguintes não são executadas

### Requirement: Registro das checagens
O sistema SHALL gravar na verificação a lista `checks` com o resultado de cada checagem executada, na ordem de execução, contendo `name`, `outcome` (a ação atribuída pela política: `PASS` para sinal `VALID`, `REJECT` ou `REVIEW` para sinal `INVALID`), `reason` quando houver, `durationMs` e `details` com os valores medidos (`sizeBytes` no tamanho, `detectedType` no tipo, `width` e `height` na resolução, `software` no sinal de edição). O sistema SHALL gravar também `policyVersion`, a versão da política que decidiu o status.

#### Scenario: Reprovação no meio do pipeline
- **WHEN** a checagem de resolução devolve `INVALID` e as demais devolvem `VALID`
- **THEN** `checks` contém os cinco resultados, com resolução `REJECT` e as outras `PASS`
- **AND** o item de resolução tem `details` com `width` e `height` da imagem

#### Scenario: Reprovação por checagem bloqueante
- **WHEN** a checagem de tamanho devolve `INVALID`
- **THEN** `checks` contém apenas o resultado de tamanho

#### Scenario: Versão da política
- **WHEN** uma verificação é concluída
- **THEN** o item gravado tem `policyVersion` igual à versão da política em uso

## ADDED Requirements

### Requirement: Política de decisão
O sistema SHALL manter uma política de decisão única, declarativa e versionada, que associa cada motivo a uma ação (`REJECT` ou `REVIEW`). Na versão inicial, `FILE_TOO_LARGE`, `FILE_TOO_SMALL`, `INVALID_FILE_TYPE`, `LOW_RESOLUTION` e `DUPLICATE_DOCUMENT` SHALL ter ação `REJECT`, e `SUSPECTED_EDIT` e `PROCESSING_ERROR` SHALL ter ação `REVIEW`.

#### Scenario: Mudar a ação de um motivo
- **WHEN** a política passa a associar `SUSPECTED_EDIT` a `REJECT` e tem sua versão incrementada
- **THEN** uma imagem editada passa a ficar `REJECTED` sem nenhuma mudança na checagem de sinal de edição
- **AND** as verificações novas gravam a nova `policyVersion`

### Requirement: Cálculo do status
O status final SHALL ser `REJECTED` se alguma checagem executada tiver ação `REJECT`; senão `MANUAL_REVIEW` se alguma tiver ação `REVIEW`; senão `APPROVED`. O `reason` da verificação SHALL ser o motivo da primeira checagem com ação `REJECT`, na ordem do pipeline, ou, sem nenhuma, o da primeira com ação `REVIEW`.

#### Scenario: Revisão sem reprovação
- **WHEN** a única checagem inválida é o sinal de edição com `SUSPECTED_EDIT`
- **THEN** a verificação fica `MANUAL_REVIEW` com `reason` igual a `SUSPECTED_EDIT`

#### Scenario: Reprovação vence revisão
- **WHEN** o sinal de edição é `INVALID` e a duplicidade também é `INVALID`
- **THEN** a verificação fica `REJECTED` com `reason` igual a `DUPLICATE_DOCUMENT`
