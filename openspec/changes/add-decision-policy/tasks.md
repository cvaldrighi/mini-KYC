## 1. Política de decisão (backend)

- [ ] 1.1 Criar `backend/src/policy` com `DECISION_POLICY` (versão `v1`, ação por motivo) e a função pura `decide`, com testes para aprovado, só revisão, reprovação vencendo revisão e motivo principal pela ordem
- [ ] 1.2 Adicionar `policyVersion` opcional ao tipo da verificação no backend e no repositório, com teste de gravação em `verificationRepository.test.ts`

## 2. Checagens devolvem sinal

- [ ] 2.1 Trocar `CheckVerdict` por `VALID`/`INVALID` e adicionar `blocking` em `VerificationCheck`; adaptar `size` e `fileType` (bloqueantes) e seus testes
- [ ] 2.2 Adaptar `resolution`, `duplicate` e `editSignals` para devolver sinal, com os testes atualizados (`npm test` no backend)

## 3. Pipeline e handler

- [ ] 3.1 Reescrever `runPipeline` para continuar após `INVALID` não bloqueante, transformar erro inesperado em `PROCESSING_ERROR` e chamar `decide`, com testes dos cenários do spec (bloqueante, não bloqueante, vários sinais, erro em cada tipo)
- [ ] 3.2 No `process-document`, gravar `policyVersion`, logar cada falha da lista `failures` e incluir `policyVersion` no log de conclusão, com testes do handler

## 4. Frontend

- [ ] 4.1 Espelhar `policyVersion` opcional em `frontend/src/domain/verification.ts` e fazer o `mockApi` acumular resultados e decidir pela mesma política, com teste para "baixa-editada.jpg" (reprovado por resolução, edição em revisão)
- [ ] 4.2 Ajustar o painel de detalhe para destacar o motivo principal e cobrir os cenários "Checagem bloqueante" e "Mais de um problema" em `VerificationSheet.test.tsx` e `ChecksTimeline.test.tsx`

## 5. Documentação e verificação

- [ ] 5.1 Atualizar o README (tabela de checagens com sinal, bloqueio e ação; linha nova em "Decisões e trade-offs") e adicionar a consulta "motivos mais frequentes" em `docs/logs-insights.md`
- [ ] 5.2 Rodar `npm test` no backend e no frontend, fazer `npm run up` e enviar `backend/fixtures/edited.jpg` e uma imagem editada de baixa resolução, conferindo no painel os dois problemas e no DynamoDB o `policyVersion`
