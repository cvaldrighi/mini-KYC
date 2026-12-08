## MODIFIED Requirements

### Requirement: Detalhe da verificação
A aplicação web SHALL abrir, ao selecionar uma verificação, um painel lateral com status, motivo principal, uma explicação do que fazer usando os valores medidos (`details`), datas e a sequência das checagens, indicando para cada uma se passou, reprovou, pediu revisão ou não foi executada. Quando mais de uma checagem não passar, o painel SHALL indicar cada uma delas na sequência, com o seu valor medido. Para verificações reprovadas, o painel SHALL oferecer o botão "Enviar outra foto".

#### Scenario: Ver checagens
- **WHEN** o usuário seleciona uma verificação reprovada por baixa resolução, sem outros problemas
- **THEN** o painel mostra tamanho, tipo, duplicidade e edição como aprovados e resolução como reprovada com o motivo

#### Scenario: Checagem bloqueante
- **WHEN** o usuário seleciona uma verificação reprovada pelo tipo do arquivo
- **THEN** o painel mostra tamanho como aprovado, tipo como reprovado, e resolução, duplicidade e edição como não executadas

#### Scenario: Mais de um problema
- **WHEN** o usuário seleciona uma verificação reprovada por baixa resolução que também tem sinal de edição
- **THEN** o painel mostra o motivo principal "Resolução abaixo do mínimo" com a explicação
- **AND** a sequência mostra resolução como reprovada e edição como em revisão, com o nome do editor

#### Scenario: Explicação com valores medidos
- **WHEN** o usuário abre uma verificação reprovada com `LOW_RESOLUTION` e `details` de 520 × 340
- **THEN** o painel mostra "A imagem tem 520 × 340 pixels. O mínimo é 600 × 400." e orienta enviar uma foto mais nítida

#### Scenario: Enviar outra foto
- **WHEN** o usuário clica em "Enviar outra foto" numa verificação reprovada
- **THEN** o painel fecha, o foco vai para a área de envio e o seletor de arquivo é aberto

#### Scenario: Sem botão para outros status
- **WHEN** a verificação está aprovada, em análise ou em revisão
- **THEN** o painel não mostra o botão "Enviar outra foto"

#### Scenario: Fechar painel
- **WHEN** o usuário pressiona Esc ou clica fora do painel
- **THEN** o painel fecha e o foco volta para a linha selecionada
