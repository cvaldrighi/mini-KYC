## Context

O pipeline (`backend/src/checks/core/pipeline.ts`) roda as checagens em ordem e para na primeira
que não devolve `PASS`. Cada checagem devolve `PASS`, `REJECT` ou `REVIEW`, ou seja, já embute a
decisão. O handler `process-document` grava `status`, `reason` e `checks`, e o frontend
(`ChecksTimeline`) mostra como "Não executada" toda checagem ausente de `checks`. O `mockApi`
reproduz a mesma regra de parar na primeira falha. Ver proposal.md (Why) para a motivação.

## Goals / Non-Goals

**Goals:**
- Uma checagem só descreve o que encontrou; a decisão fica num único lugar, fácil de ler e testar.
- Mostrar todos os problemas de um documento analisável numa única verificação.
- Manter o contrato da API e os registros antigos válidos, sem migração.

**Non-Goals:**
- Tornar a política configurável em tempo de execução (variável de ambiente, tabela, interface).
- Paralelizar as checagens: elas continuam sequenciais e baratas.

## Decisions

- **Sinal em vez de veredito.** `CheckVerdict` passa a ser
  `{ signal: 'VALID'; details? } | { signal: 'INVALID'; reason; details? }`, como em plataformas
  de KYC. Alternativa considerada: manter `PASS/REJECT/REVIEW` na checagem e só mudar o
  pipeline para não parar; descartada porque a regra de negócio continuaria espalhada.
- **A política é um objeto de dados, não um `switch`.** Um módulo `backend/src/policy` exporta
  `DECISION_POLICY = { version: 'v1', actions: Record<Reason, 'REJECT' | 'REVIEW'> }` e uma função
  pura `decide(signals, policy)` que devolve `status`, `reason` e as ações por checagem. O tipo
  `Record<Reason, ...>` faz o TypeScript exigir uma ação para todo motivo novo. A política é
  injetável no pipeline para os testes trocarem as ações (como no cenário "Mudar a ação de um
  motivo").
- **Bloqueio declarado na checagem.** `VerificationCheck` ganha `blocking?: boolean`, verdadeiro em
  `size` e `fileType`. Alternativa: lista de bloqueantes no pipeline; descartada porque quem sabe que
  sem um arquivo válido nada mais faz sentido é a própria checagem. O bloqueio é uma propriedade
  técnica (dá para analisar o resto?), não de negócio, por isso fica fora da política.
- **`outcome` gravado continua `PASS/REJECT/REVIEW`.** O pipeline grava em cada `CheckResult` a ação
  que a política atribuiu. O frontend e os registros antigos continuam funcionando, e o sinal pode
  ser derivado (`PASS` = `VALID`). Alternativa: gravar `signal` e `action` separados; adiada para
  não mudar a API sem necessidade.
- **Motivo principal pela ordem do pipeline.** O primeiro `REJECT`, senão o primeiro `REVIEW`. É
  determinístico e coincide com o comportamento atual quando só há um problema.
- **`policyVersion` gravada na verificação.** Permite saber qual política decidiu cada caso quando
  as ações mudarem (auditoria). É uma string (`'v1'`) incrementada à mão junto com a mudança.
- **Erro inesperado vira sinal.** Num check não bloqueante, o pipeline captura o erro, registra o
  item com `PROCESSING_ERROR` e segue; o erro volta em `failures` (lista) para o handler logar. Num
  bloqueante, interrompe como hoje. `FileDownloadError` continua sendo repassada.
- **Frontend sem mudança estrutural.** `ChecksTimeline` já desenha cada checagem pelo próprio
  `outcome`; basta o painel deixar claro qual é o motivo principal. O `mockApi` passa a acumular os
  resultados e a decidir com a mesma regra, para que um arquivo "baixa-editada.jpg" mostre os dois
  problemas.

## Risks / Trade-offs

- [A duplicidade agora grava o hash mesmo de documentos que serão reprovados por resolução] → um
  reenvio do mesmo arquivo passa a ser `DUPLICATE_DOCUMENT` além de `LOW_RESOLUTION`; o status não
  muda (já era reprovado) e o histórico de hashes fica mais completo, o que é desejável.
- [Mais trabalho por verificação reprovada: o arquivo é baixado e analisado por inteiro] → as
  checagens levam milissegundos; o tempo do pipeline aparece no dashboard para conferir.
- [Política e mock do frontend podem divergir] → os tipos de domínio já são espelhados à mão; a
  tabela da política vai para o README como referência única.

## Migration Plan

Deploy normal com `npm run up`. Registros antigos não têm `policyVersion` e têm `checks` truncados;
o frontend trata os dois casos como hoje. Rollback: redeploy do commit anterior, sem dados a desfazer.
