---
description: Checklist antes de finalizar uma versão (PR ajustes/vX.Y)
---
Confira e relate, item a item, para o PR/versão $ARGUMENTS:

1. `CHANGELOG.md`: seção da versão com problema / causa / solução / objetos SAP, objetos a atualizar no SAP e open topics.
2. Change history (71 colunas, data + Alexandre Marcondes Silva + versão) em todo `.txt` alterado; linhas ≤ 132; nenhum FORM duplicado.
3. DDIC/mensagens alterados → `tools/spec.py` / `ZSD_BR_NFSE_DDIC.md` atualizados e `ZSD_BR_NFSE_DDIC_GEN.txt` regerado (`cd ZSD_BR_NFSE/tools && python3 build.py`).
4. `ZSD_BR_NFSE_Design.md` e `ZSD_BR_NFSE/README.md` refletem a versão.
5. Evidências: roteiro preenchido em `ZSD_BR_NFSE_Evidencias_Teste.md` e exports no SharePoint (IT Unit test Documentation); issues da versão fechadas com comentário de evidência.
6. Descrição do PR atualizada (problemas, objetos SAP, testes). Merge só com pedido explícito do usuário.
