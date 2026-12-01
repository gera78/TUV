# CLAUDE.md – Projeto ZSD_BR_NFSE (TÜV Rheinland Ductor)

Guia para trabalho assistido por IA neste repositório. Leia antes de alterar qualquer arquivo.

## 1. O projeto

- **O quê:** programa ABAP que lê uma planilha Excel (.xlsx/.xlsm) de NFS-e, grava as linhas em tabelas Z de log, valida cada linha e cria uma **Nota Fiscal Writer** (equivalente à J1B1N) via `BAPI_J_1B_NF_CREATEFROMDATA`. A NFS-e é enviada à Prefeitura de São Paulo pelo padrão (J1BNFE). Há também log em ALV, arquivo de saída CSV no layout do portal da PMSP e funções de administração.
- **Cliente / ambiente:** TÜV Rheinland Ductor – empresa **5596**, local de negócio **0001**, tipo de NF **Z2**, SAP S/4HANA (notas da Reforma Tributária em implantação).
- **Programas:** `ZSD_BR_NFSE_UPLOAD` (usuário, opções 1–3) e `ZSD_BR_NFSE_UPLOAD_ADM` (admin, opções 1–5). Desenvolvedor original: Renato Santos (v0.4, 10/2026). Alterações a partir da v0.5: **Alexandre Marcondes Silva**.
- **O código-fonte vive no SAP.** Os arquivos `.txt` deste repositório são cópias das includes/programas para versionamento e revisão; a ativação é feita copiando o arquivo inteiro para a SE38/SE80.

## 2. Mapa dos arquivos (`ZSD_BR_NFSE/`)

| Arquivo | Objeto SAP | Conteúdo |
|---|---|---|
| `ZSD_BR_NFSE_UPLOAD.txt` | Report | Programa do usuário: includes TOP, SCR, F01, F03, ALV |
| `ZSD_BR_NFSE_UPLOAD_ADM.txt` | Report | Programa admin: includes TOP, SCR_ADM, F01, F02_ADM, F03, ALV |
| `ZSD_BR_NFSE_TOP.txt` | Include | Constantes (`GC_*`, nomes de parâmetro `GC_P_*`), tipos, dados globais, definição de `LCL_ALV_EVENTS` |
| `ZSD_BR_NFSE_SCR.txt` / `_SCR_ADM.txt` / `_SCR_COM.txt` | Includes | Telas de seleção (usuário, admin, bloco comum) |
| `ZSD_BR_NFSE_F01.txt` | Include | Núcleo: upload Excel (`READ_EXCEL`, `BUILD_LAYOUT`, `CHECK_LAYOUT`, `MAP_ROWS_TO_DATA`), validações (`VALIDATE_LINE`, `CHECK_LINE_CONFIG`, `ADD_CONFIG_LOG`), duplicidade, criação da NF (`CREATE_NF`, `SIMULATE_NF`, `BUILD_BAPI_HEADER/ITEM/TAXES/TEXTS/NFCHECK`), log, parâmetros (`GET_PARAM*`, `SET_COMPONENT`) |
| `ZSD_BR_NFSE_F02_ADM.txt` | Include | Admin: manutenção de parâmetros, expurgo LGPD, reprocessamento |
| `ZSD_BR_NFSE_F03.txt` | Include | Opção 3: arquivo de saída CSV (73 colunas, layout do portal PMSP) |
| `ZSD_BR_NFSE_ALV.txt` | Include | ALVs (resultado, log, exportação) e eventos |
| `ZSD_BR_NFSE_PARM_LOAD.txt` | Report | Carga **opcional** de propostas de parâmetros na `ZSD_BR_NFSE_PARM` (o programa principal não depende dele) |
| `ZSD_BR_NFSE_DDIC_GEN.txt` | Report | Gerador do DDIC (domínios, elementos, tabelas, mensagens). **Gerado** por `tools/build.py` – não editar à mão |
| `tools/spec.py` / `tools/template.abap` / `tools/build.py` | – | Fonte do gerador: `spec.py` (domínios, elementos, tabelas), `template.abap` (código), mensagens lidas do `ZSD_BR_NFSE_DDIC.md` seção 6. Rodar `cd ZSD_BR_NFSE/tools && python3 build.py` |
| `ZSD_BR_NFSE_Design.md` | – | Desenho funcional/técnico (layout da planilha, BAPI, parâmetros, mensagens, pendências P1–P29) |
| `ZSD_BR_NFSE_DDIC.md` | – | Especificação do dicionário e da classe de mensagens `ZSD_BR_NFSE_MSG` (fonte das mensagens do gerador) |
| `ZSD_BR_NFSE_NFCHECK.md` | – | Check string da NF Writer (47 posições de `CHECK_NF_BAPI`) |
| `ZSD_BR_NFSE_Evidencias_Teste.md` | – | Evidências de teste por issue e roteiros de teste |
| `ZSD_BR_NFSE_Mensagens_Validacao_Linha.docx` | – | Especificação Word das mensagens de validação de linha |
| `CHANGELOG.md` | – | Histórico por versão, open topics |
| `README.md` | – | Índice da documentação e estado atual |

## 3. Regras obrigatórias

### Código ABAP
- **Inglês** em código, comentários, textos de tela e mensagens (guideline TÜV). Documentação (.md, issues, PRs) em **português**.
- Linhas ABAP com no máximo **132** caracteres.
- Cabeçalho padrão em toda include/programa (Date, Developer, IT/Business Responsible, Functional description, Authorization logic, **Change history**). O bloco tem **71 colunas** (`* ` + texto em 68 + `*`). Cada alteração ganha entrada `dd.mm.yyyy  Alexandre Marcondes Silva` + `vX.Y - …`.
- Campos opcionais ou dependentes de nota SAP nas estruturas da BAPI: usar **`SET_COMPONENT`** (só preenche se o campo existir). Campos confirmados na SE11 podem ser atribuídos direto.
- **Nunca** localizar um FORM pelo texto `"FORM nome"` sem excluir `PERFORM nome` – esse erro duplicou FORMs e impediu a ativação da F01 (issue #11). Depois de qualquer edição: conferir FORMs duplicados (`grep -n "^FORM " … | awk '{print $2}' | sort | uniq -d`).
- Validações de configuração (023/025) passam por `ADD_CONFIG_LOG` (aviso só no Validate only).
- Ao mudar DDIC ou mensagens: atualizar `tools/spec.py` / `ZSD_BR_NFSE_DDIC.md` e **regerar** `ZSD_BR_NFSE_DDIC_GEN.txt` com `tools/build.py` (o `assert` de quantidade de mensagens deve ser ajustado). O gerador nunca altera objetos existentes no SAP – mudanças em tabelas/mensagens existentes são manuais (SE11/SE91).

### SAP é a fonte da verdade
- Quando o usuário enviar o código **ativo no SAP**, gravar no repositório **antes** de propor mudanças (commit "Sync with SAP …"), normalizando CRLF → LF. Revisar o diff ignorando formatação do pretty printer.
- Nunca supor que o SAP tem a versão do repositório: perguntar/conferir (ex.: o layout novo só funcionou depois de ativar a F01 da v0.8).

### Fluxo de trabalho
- Branch `ajustes/vX.Y` a partir de `main` → commits → PR para `main` → merge só quando o usuário pedir.
- GitHub via `gh api` REST (porcelain `gh pr/issue` não funciona neste ambiente).
- Commits: autor `MarconDZ <a2.souzansilva@gmail.com>`, mensagem em inglês, com as linhas de atribuição Co-Authored-By / Claude-Session.
- Cada versão: seção no `CHANGELOG.md` com **problema / causa / solução / objetos SAP**, objetos a atualizar e open topics; Design atualizado; change history nos cabeçalhos.
- Problemas: uma **issue** por problema; fechar só com **evidência** (comentário com antes/depois e arquivos).
- Evidências de teste: exports `J_1BNFDOC` / `J_1BNFLIN` / `J_1BNFSTX` no SharePoint **DZeeTech-Projects › TUV › 2_Technical Documentation › IT Unit test Documentation** (conector Microsoft 365) e registro em `ZSD_BR_NFSE_Evidencias_Teste.md`.
- Sempre informar ao usuário **quais objetos copiar/ativar no SAP** (TOP antes da F01) e que nada foi testado no SAP pela IA.

## 4. Fatos técnicos confirmados no sistema

| Tema | Fato |
|---|---|
| BAPI | `BAPI_J_1B_NF_CREATEFROMDATA`: saída **`E_DOCNUM`** (não `DOC_NUMBER` – causava dump); `NFCHECK` LIKE `BAPI_J_1BNFCHECK`; `SIMULATION` (`J_1BNFE_SIMULATE`); tabelas `OBJ_PARTNER`, `OBJ_ITEM`, `OBJ_ITEM_ADD`, `OBJ_ITEM_TAX`, `OBJ_HEADER_MSG`, `OBJ_HEADER_TEXT`, `RETURN` |
| Check string | `BAPI_J_1BNFCHECK-CHEKCON` CHAR 50; 47 posições usadas; checks 13, 27 e 28 desligados (item de serviço) – `BUILD_BAPI_NFCHECK` |
| CFOP | `BAPI_J_1BNFLIN-CFOP` = `J_1BCFOP_OLD` **CHAR 5** (corta → "593/3A"); usar **`CFOP_10`** (`J_1BCFOP`, CHAR 10), formato interno `5933AA` |
| Item de serviço | `TMISS = 'X'` (sem ICMS/IPI) e `INCLTX = 'X'` (preço com ISS); sem `TAXLW1`/`TAXLW2`; `BWKEY` = `T001W-BWKEY` |
| Retenções | `BAPI_J_1BNFSTX-WITHHOLD = 'X'` e `TAXINNET = 'X'` (`SET_WITHHELD`) |
| Cabeçalho | `NFESRV = 'X'`, `MUNICIPAL = 'X'`; parceiro **RE**; `NFNUM` NUMC 6 = RPS |
| CBS/IBS | Em **`OBJ_ITEM_ADD`** (`BAPI_J_1BNFLIN_ADD`): `TAXSITUATION`, `CST`, `CCLASSTRIB`, `CCLASSTRIBREG` (também existem `TAXSITUATIONREG`, `CSTREG`, `TAXSITUATIONIS`, `CSTIS`, `CCLASSTRIBIS`) |
| Texto de cabeçalho | `BAPI_J_1BNFTEXTHEADER`: `DOCNUM`, `TEXT_ID` (TDID), `TEXT_FORM` (TDFORMAT), `TEXT_LINE` (TDLINE 132) |
| infCpl (XML) | Não vem da BAPI: BAdI `J_1BNF_ADD_DATA`, implementação `ZI_NFE_ADD_DATA`, campo `ES_HEADER-INFCPL` (bloco 0a proposto, fora deste repositório) |
| NF de referência | **226744** – NF de serviço correta criada pelo faturamento SD (empresa 5590): base de comparação campo a campo |
| Layout da planilha | Aba "Emissão NF - Ductor", cabeçalho na linha 2, dados a partir da linha 3; layout 12/2026 com **56 colunas (A–BD)**, PIS/COFINS em J, K, P, Q (`GC_LAST_COLUMN`) |

## 5. Estado e pendências
Ver [`ZSD_BR_NFSE/README.md`](ZSD_BR_NFSE/README.md) e [`ZSD_BR_NFSE/CHANGELOG.md`](ZSD_BR_NFSE/CHANGELOG.md).

## Agentes

- **`nfse-dev`** (`.claude/agents/nfse-dev.md`) – desenvolvimento: causa, alteração, branch, PR, issues, resultado para o usuário.
- **`nfse-test`** (`.claude/agents/nfse-test.md`) – testes: roteiro, leitura das evidências no SharePoint, comparação com a NF do SD 226744, registro em `ZSD_BR_NFSE_Evidencias_Teste.md`, pedido de evidências e fechamento de issues.

O `nfse-dev` passa para o `nfse-test` quando há algo a testar; o `nfse-test` devolve ao `nfse-dev` quando a evidência mostra um problema novo.
