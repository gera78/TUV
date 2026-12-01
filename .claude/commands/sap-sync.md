---
description: Gravar no repositório o código ativo no SAP enviado pelo usuário e listar o que mudou
---
O usuário enviou includes/programas do ZSD_BR_NFSE como estão ativos no SAP ($ARGUMENTS).

1. Copie cada arquivo para `ZSD_BR_NFSE/ZSD_BR_NFSE_<NOME>.txt`, removendo CRLF e garantindo quebra de linha final. Não altere mais nada.
2. Compare com a versão anterior ignorando formatação do pretty printer (espaços/quebras) e liste as mudanças de lógica por FORM.
3. Confira FORMs duplicados: `grep -n "^FORM " ZSD_BR_NFSE/ZSD_BR_NFSE_F01.txt | awk '{print $2}' | sort | uniq -d`.
4. Commit "Sync with SAP: <arquivos> as active on <data>" com a lista das mudanças, autor MarconDZ, no branch de trabalho atual.
5. Aponte ao usuário possíveis erros encontrados (sem corrigir ainda) e registre-os como open topics no `ZSD_BR_NFSE/CHANGELOG.md` da versão em andamento.
