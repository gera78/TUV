# ZSD_BR_NFSE – Upload Excel → Nota Fiscal Writer (NFS-e São Paulo)

TÜV Rheinland Ductor – empresa 5596. Regras para trabalho com IA: [`../CLAUDE.md`](../CLAUDE.md).

## Documentação

| Documento | Conteúdo |
|---|---|
| [ZSD_BR_NFSE_Design.md](ZSD_BR_NFSE_Design.md) | Desenho funcional/técnico: layout da planilha, BAPI, parâmetros, mensagens, pendências (P1–P29) |
| [ZSD_BR_NFSE_DDIC.md](ZSD_BR_NFSE_DDIC.md) | Dicionário, parâmetros e classe de mensagens `ZSD_BR_NFSE_MSG` |
| [ZSD_BR_NFSE_NFCHECK.md](ZSD_BR_NFSE_NFCHECK.md) | Check string da NF Writer (`BUILD_BAPI_NFCHECK`) |
| [ZSD_BR_NFSE_Evidencias_Teste.md](ZSD_BR_NFSE_Evidencias_Teste.md) | Evidências de teste por issue e roteiros |
| [ZSD_BR_NFSE_Mensagens_Validacao_Linha.docx](ZSD_BR_NFSE_Mensagens_Validacao_Linha.docx) | Especificação Word das mensagens de validação de linha |
| [CHANGELOG.md](CHANGELOG.md) | Histórico por versão e open topics |
| [tools/](tools/) | Gerador do DDIC (`build.py` → `ZSD_BR_NFSE_DDIC_GEN.txt`) |

Evidências (exports das NFs): SharePoint DZeeTech-Projects › TUV › 2_Technical Documentation › IT Unit test Documentation.

## Código (cópia das includes ativas no SAP)

| Arquivo | Objeto |
|---|---|
| [ZSD_BR_NFSE_UPLOAD.txt](ZSD_BR_NFSE_UPLOAD.txt) / [ZSD_BR_NFSE_UPLOAD_ADM.txt](ZSD_BR_NFSE_UPLOAD_ADM.txt) | Programas usuário / admin |
| [ZSD_BR_NFSE_TOP.txt](ZSD_BR_NFSE_TOP.txt) | Declarações globais |
| [ZSD_BR_NFSE_SCR.txt](ZSD_BR_NFSE_SCR.txt), [ZSD_BR_NFSE_SCR_ADM.txt](ZSD_BR_NFSE_SCR_ADM.txt), [ZSD_BR_NFSE_SCR_COM.txt](ZSD_BR_NFSE_SCR_COM.txt) | Telas de seleção |
| [ZSD_BR_NFSE_F01.txt](ZSD_BR_NFSE_F01.txt) | Upload, validações, criação da NF |
| [ZSD_BR_NFSE_F02_ADM.txt](ZSD_BR_NFSE_F02_ADM.txt) | Funções do admin |
| [ZSD_BR_NFSE_F03.txt](ZSD_BR_NFSE_F03.txt) | Arquivo de saída CSV |
| [ZSD_BR_NFSE_ALV.txt](ZSD_BR_NFSE_ALV.txt) | ALVs |
| [ZSD_BR_NFSE_PARM_LOAD.txt](ZSD_BR_NFSE_PARM_LOAD.txt) | Carga opcional de parâmetros |
| [ZSD_BR_NFSE_DDIC_GEN.txt](ZSD_BR_NFSE_DDIC_GEN.txt) | Gerador do DDIC (gerado) |

## Versões

| Versão | Data | Autor | Situação |
|---|---|---|---|
| 0.4 | 09–12.10.2026 | Renato Santos | Versão inicial |
| 0.5 | 04–06.11.2026 | Alexandre Marcondes Silva | PR #1 – mergeado (dump E_DOCNUM, 8B 660/685/150/151, check string, item de serviço, classe A) |
| 0.6 | 06.11.2026 | Alexandre Marcondes Silva | PR #2 – mergeado (CFOP em `CFOP_10`) |
| 0.7 | 06.11–01.12.2026 | Alexandre Marcondes Silva | PR #3 – mergeado (simulação no Validate only, CBS/IBS em `OBJ_ITEM_ADD`, sincronização com o SAP de 01.12.2026) |
| 0.8 | 01.12.2026 | Alexandre Marcondes Silva | PR #17 – mergeado (layout 56 colunas com PIS/COFINS, tipos PIS/COFINS, texto de cabeçalho, CSV 56/57). Testes pendentes: T04 (erro 007), T05, T10 |

## Issues

- Fechadas com evidência: #4 (simulação), #5–#14 (v0.5/v0.6), #15 (CBS/IBS), #16 (layout novo – T01 aceito em 01.12.2026).
- Abertas: nenhuma no momento.

## Open topics e pendências

| # | Tema |
|---|---|
| OT12 | Total da NF 2.040,00 com `SEND_CBS_IBS` ligado (CBS/IBS devidos somados) – decisão fiscal |
| OT13 | `TAXLW3` e tipo de ISS fixos no código × parâmetros e validações 023/025 |
| OT14 | Domicílio fiscal do ISS só `SP` para serviço dentro de SP (NF do SD: `SP 3550308`) |
| OT15 | `ZSD_BR_NBS_DETER` (fora do repositório) e zeros do código de serviço × parâmetros por código |
| OT7 / OT8 | `HDR_TEXT_ID` a definir; `infCpl` via BAdI `ZI_NFE_ADD_DATA` (bloco 0a) |
| P1 / P1a | Série e uso do `NFNUM` (RPS) |
| P25 | Material (`MATNR`) determinado pelo código de serviço |
| Testes v0.8 | Pendentes T04 (caso com erro 007), T05 (aviso 023), T10 (CSV – NFS-e autorizada); configuração `COLLCODE` e texto PT do material 4083 |
| Estorno | NFs de teste 226751–226753, 226756, 226758, 226759, 226761, 226764, 226771 antes de enviar à Prefeitura |

Detalhes em [CHANGELOG.md](CHANGELOG.md).

## Agentes de IA

No Codex, as instruções do agente `nfse-dev` ficam em [`AGENTS.md`](../AGENTS.md), na raiz do repositório. A configuração adapta o agente original do Claude Code para as ferramentas disponíveis no Codex, mantendo as regras de desenvolvimento ABAP e a exigência de autorização para publicação externa.

| Agente | Arquivo | Para quê |
|---|---|---|
| `nfse-dev` | [`.claude/agents/nfse-dev.md`](../.claude/agents/nfse-dev.md) | Analisar problemas, alterar código/documentação, abrir branch e PR, registrar issues e resultados |
| `nfse-test` | [`.claude/agents/nfse-test.md`](../.claude/agents/nfse-test.md) | Montar o roteiro, ler as evidências do SharePoint, comparar com a NF de referência, registrar resultados e pedir o que falta para fechar issues |

Comandos: `/sap-sync` (gravar código ativo do SAP antes de alterar) e `/release-check` (checklist antes de fechar uma versão).
