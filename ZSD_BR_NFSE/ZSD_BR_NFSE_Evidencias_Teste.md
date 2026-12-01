# ZSD_BR_NFSE – Evidências de teste das soluções

Testes de 06.11.2026 (empresa 5596, local de negócio 0001, tipo de NF Z2, cliente 2632597 – WINITY S.A., serviço de R$ 2.000,00, ISS 5%, CSLL 1%, IRRF 1,5%), executados por MARCONDESA.

**Fonte das evidências:** exports das tabelas da NF (`J_1BNFDOC` cabeçalho, `J_1BNFLIN` item, `J_1BNFSTX` impostos) em SharePoint *DZeeTech-Projects › TUV › 2_Technical Documentation › IT Unit test Documentation*, e o log do `ZSD_BR_NFSE` copiado na conversa de desenvolvimento.

## 1. NFs e arquivos

| NF (DOCNUM) | Criada | Versão do programa | Cabeçalho | Item | Impostos | Observação |
|---|---|---|---|---|---|---|
| — | 06.11 09:08 | antes das correções | – | – | – | Log com 8B 660, 8B 150, 8B 151, 8B 685; NF não criada |
| 226751 / 226752 / 226753 | 06.11 10:04 / 10:28 / 10:55 | 0.5 parcial (E_DOCNUM, BWKEY, 025, check string) | `EXPORT_20261106_130429.xlsx` | `EXPORT_20261106_130520.xlsx` | `EXPORT_20261106_130611.xlsx` | Primeiras NFs criadas pelo programa |
| **226744** (referência) | 02.11 (SD) | – | `EXPORT_20261106_133016.xlsx` | `EXPORT_20261106_133131.xlsx` | `EXPORT_20261106_133418.xlsx` | NF de serviço **correta** criada pelo faturamento SD (empresa 5590) |
| 226756 | 06.11 16:50 | 0.5 + item de serviço | `EXPORT_20261106_165420.xlsx` | `EXPORT_20261106_170353.xlsx` | – | Alterada manualmente às 16:52 (CFOP 5933/AA) – não usar como evidência do programa |
| **226758** | 06.11 17:29 | 0.5 final | `EXPORT_20261106_173216.xlsx` | `EXPORT_20261106_173304.xlsx` | `EXPORT_20261106_173356.xlsx` | Criada pelo programa, sem alteração posterior |
| **226759** / **226761** | 06.11 17:52 / 19:17 | 0.6 (CFOP_10) | `EXPORT_20261106_195409.xlsx` | `EXPORT_20261106_195456.xlsx` | `EXPORT_20261106_195524.xlsx` | Criadas pelo programa; parâmetro `TAXLW3` = I02 |
| **226771** | 10.11 18:47 | 0.7 (OBJ_ITEM_ADD, `SEND_CBS_IBS` ligado) | `EXPORT_20261110_184901.xlsx` | `EXPORT_20261110_184934.xlsx` | `EXPORT_20261110_185002.xlsx` | Criada pelo programa; CBS/IBS enviados |

## 2. Evidência por solução

### #5 – Dump "function parameter ... is unknown" (E_DOCNUM) – PR #1

| | Antes | Depois |
|---|---|---|
| Execução real | Dump na chamada da BAPI | NFs 226751–226753 e 226758 criadas; cabeçalho "NF via BAPI" = **X** |

Arquivos: `EXPORT_20261106_130429.xlsx`, `EXPORT_20261106_173216.xlsx`.
A testar: falha forçada da chamada → mensagem 047 no log, sem dump.

### #6 – 8B 685 Valuation area is not assigned to plant 5596 – PR #1

| Campo (`J_1BNFLIN`) | Antes (09:08) | Depois (226751, 226758) |
|---|---|---|
| Valuation Area (`BWKEY`) | vazio → 8B 685 | **5596** |
| Plant | 5596 | 5596 |

Arquivos: `EXPORT_20261106_130520.xlsx`, `EXPORT_20261106_173304.xlsx`.

### #7 – 8B 660 Enter the usage of the material – PR #1

| Campo (`J_1BNFLIN`) | Antes (09:08) | Depois (226751, 226758) |
|---|---|---|
| Material Usage (`MATUSE`) | vazio → 8B 660 | **1** |
| NF Item Type (`ITMTYP`) | – | 1 |

Arquivos: `EXPORT_20261106_130520.xlsx`, `EXPORT_20261106_173304.xlsx`.
A testar: parâmetro com `Z_OUTPUT` vazio → mensagem 025 (aviso no Validate only).

### #8 – 8B 150 / 8B 151 Tax situation / NCM missing – PR #1

| | Antes (09:08) | Depois (226751, 226758) |
|---|---|---|
| Resultado | 8B 150 e 8B 151, NF não criada | NF criada com Material Group e NCM (Control Code) vazios – checks 13, 27 e 28 desligados (`NFCHECK-CHEKCON`) |

Arquivos: `EXPORT_20261106_130520.xlsx`, `EXPORT_20261106_173304.xlsx`.

### #9 – Descrição do serviço na J1B3N (OBJ_HEADER_TEXT) – PR #1

Sem evidência ainda: os exports não incluem os textos da NF e o parâmetro `HDR_TEXT_ID` não foi definido (OT7).
A testar: com `HDR_TEXT_ID` preenchido, texto da coluna AH nos textos de cabeçalho da J1B3N; com vazio, nas mensagens de cabeçalho.

### #10 – Total da NF 2.100 e retenções sem flag – PR #1

| Campo | NF do SD 226744 (referência) | Antes – 226751 | **Depois – 226758** |
|---|---|---|---|
| Total value incl. tax (`J_1BNFDOC`) | = serviço (17.654,93) | 2.100,00 ❌ | **2.000,00** ✅ |
| NF partner function | RE | AG | **RE** ✅ |
| Service NF/NF-e (`NFESRV`) | X | vazio | **X** ✅ |
| Municipal Fiscal Document | X | vazio | **X** ✅ |
| Tax Category | R | N | **R** ✅ |
| Service/No ICMS-IPI (`TMISS`) | X | vazio | **X** ✅ |
| Incl. ICMS/ISS (`INCLTX`) | X | vazio | **X** ✅ |
| Net Price / Value com imposto | = líquido | 2.100 / 2.100 | **2.000 / 2.000** ✅ |
| ICMS / IPI law | vazias | ISS / ISS | **vazias** ✅ |
| Tax situation ICMS / IPI | vazia / 0 | 90 / 99999 | **vazia / 0** ✅ |
| Retenção CSLL (ICSQ) – Withholding Tax / Tax Incl. in Net Value | X / X | vazio / vazio | **X / X** ✅ |
| Retenção IRRF (IIRW) – Withholding Tax / Tax Incl. in Net Value | X / X | vazio / vazio | **X / X** ✅ |

Arquivos: referência `EXPORT_20261106_133016/133131/133418.xlsx`; antes `EXPORT_20261106_130429/130520/130611.xlsx`; depois `EXPORT_20261106_173216/173304/173356.xlsx`.

### #11 – Include F01 não ativava (FORMs duplicados) – PR #1

| | Antes | Depois |
|---|---|---|
| Ativação da `ZSD_BR_NFSE_F01` | Erro de sintaxe (FORMs duplicados) | Ativada; NFs 226756 e 226758 criadas com a versão corrigida |

### #12 – Tabela ZSD_BR_NFSE_PARM classe de entrega A – PR #1

Sem evidência de teste ainda.
A testar: SE11 mostra classe de entrega A; SM30 em produção mantém parâmetros sem pedir ordem de transporte.

### #13 – Mensagens 023/025 como aviso só no Validate only – PR #1

Sem evidência de teste ainda.
A testar: Validate only com parâmetro faltando → 025 tipo W, linha com status V; execução real → sem 023/025, erro vem do retorno da BAPI.

### #14 – CFOP gravado como 593/3A – PR #2

| Campo | NF do SD 226744 | Antes – 226758 | Depois |
|---|---|---|---|
| CFOP (`J_1BNFLIN`) | 6933/AA | **593/3A** ❌ (parâmetro 5933AA, campo `CFOP` antigo CHAR 5) | **5933/AA** ✅ (226759, 226761) |
| Operation Nature (`J_1BNFDOC`) | Prestação de serviço tributado pelo ISSQN | **vazia** ❌ | **Prestação de serviço tributado pelo ISSQN** ✅ (226759, 226761) |

Arquivos: antes `EXPORT_20261106_173216.xlsx`, `EXPORT_20261106_173304.xlsx`; depois `EXPORT_20261106_195409.xlsx`, `EXPORT_20261106_195456.xlsx`.

### #15 – Campos CBS/IBS do item (aba Taxes II) – PR #3

| Campo (`J_1BNFLIN`) | NF do SD 226744 | Antes – 226758 / 226764 | **Depois – 226771** |
|---|---|---|---|
| Tax Situation for CBS and IBS | A01 | vazio ❌ | **A01** ✅ |
| Tax Situation Code for CBS and IBS | 000 | vazio ❌ | **000** ✅ |
| Tax Classification Code for CBS and IBS | 000001 | vazio ❌ | **000001** ✅ |
| State IBS Rate / CBS Rate | – | – | 0,10 / 0,90 |

Linhas de imposto da 226771 (`EXPORT_20261110_185002.xlsx`): CBS1 (CBS devido 0,90% = 18,00), CBSC (CBS retido 18,00 – Withholding Tax / Tax Incl. in Net Value = X), IB1S (IBS devido 0,10% = 2,00), IBCS (IBS retido 2,00 – X / X), ICSQ, IIRW (X / X), ISSE.

Arquivos: `EXPORT_20261110_184901.xlsx`, `EXPORT_20261110_184934.xlsx`, `EXPORT_20261110_185002.xlsx`.

## 2a. Resultado do teste de 10.11.2026 (NF 226771, versão 0.7)

| Ponto | Resultado |
|---|---|
| CBS/IBS no item (#15) | ✅ A01 / 000 / 000001 |
| CFOP / natureza da operação | ✅ 5933/AA / Prestação de serviço tributado pelo ISSQN |
| Parceiro RE, Service NF/NF-e, Municipal | ✅ |
| Retenções (CSLL, IRRF, CBS, IBS) com flags | ✅ |
| **Total da NF** | ❌ **2.040,00** para serviço de 2.000,00 – CBS (18,00) e IBS (2,00) devidos somados ao total (linhas CBS1 / IB1S sem "Tax Incl. in Net Value") – **novo problema** |
| Descrição do material | ⚠️ ainda em inglês – material 4083 provavelmente sem texto em português na MAKT (o programa usa o idioma de logon como reserva) |
| Série | ⚠️ vazia – parâmetro `NF_SERIES` não criado? |
| Código de recolhimento | ⚠️ vazio – parâmetro `COLLCODE` não criado, ou campo com outro nome na `BAPI_J_1BNFSTX` |
| Lei ISS / situação | I02 / A (parâmetro `TAXLW3`; NF do SD: I01 / T) |

## 3. Encerramento dos testes (06.11.2026)

Testes encerrados com as NFs 226758 (v0.5), 226759 e 226761 (v0.6). Resultado:

| Solução | Resultado |
|---|---|
| #5, #6, #7, #8, #10, #11 | ✅ Confirmadas |
| #14 CFOP | ✅ Confirmada – 226759 / 226761: CFOP 5933/AA e natureza da operação preenchida |
| #9 texto de cabeçalho | ⚪ Não testado – depende de `HDR_TEXT_ID` (OT7) |
| #12 classe de entrega A | ⚪ Não testado (configuração DDIC) |
| #13 023/025 como aviso | ⚪ Não testado (Validate only) |
| #4 simulação no Validate only (PR #3, v0.7) | ⚪ Não testado – v0.7 ainda não ativada no sistema (226759/226761 sem série 1, descrição em EN e sem código de recolhimento) |

Observações dos últimos testes (para o fiscal):

| Campo | NF do SD 226744 | 226759 / 226761 |
|---|---|---|
| Lei ISS / situação tributária ISS | I01 / T | **I02 / A** (parâmetro `TAXLW3` = I02) |
| Tipo de imposto do ISS | ISSA (ISSP, domicílio SP 3550308) | ISSE (ISSS) |
| Código de recolhimento das retenções | 5952 / 1708 | vazio (v0.7 / parâmetro `COLLCODE`) |
| Série | 1 | vazia (v0.7 / parâmetro `NF_SERIES`) |
| Descrição do material | Português | inglês (v0.7) |

NFs de teste a estornar antes de qualquer envio à Prefeitura (J1BNFE): 226751, 226752, 226753, 226756, 226758, 226759, 226761, 226764, 226771, 226834.

## 4. Roteiro de teste – versão 0.8 (PR #17)

Arquivo: **"Emissão NFS novo formato (003).xlsm"**, aba "Emissão NF - Ductor". Linha de referência: linha 3 – WINITY (cliente 2632597), serviço R$ 2.000,00, código 1902, dentro de SP, ISS não retido.

| Coluna | J PIS DEV. | K COFINS DEV. | L CBS DEV. | M IBS DEV. | N INSS | O IRRF | P PIS RET. | Q COFINS RET. | R CSLL | S ISS | T Alíq. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Valor | 33,00 | 152,00 | 18,00 | 2,00 | 0 | 30,00 | 13,00 | 60,00 | 20,00 | 100,00 | 5% |

**Pré-requisitos:** `ZSD_BR_NFSE_TOP`, `ZSD_BR_NFSE_F01`, `ZSD_BR_NFSE_F03` da branch `ajustes/v0.8` ativados; parâmetros `TAXTYP_PIS`, `TAXTYP_COF`, `TAXTYP_PIS_WHT`, `TAXTYP_COF_WHT` (propostas IPSN / ICON / IPSQ / ICOQ); opcional `COLLCODE` IPSQ / ICOQ = 5952.

| ID | Teste | Passos | Resultado esperado | Obtido | OK/NOK |
|---|---|---|---|---|---|
| T01 | Layout novo aceito (#16) | Upload do arquivo novo em **Validate only** | Sem mensagem 001; linhas válidas com status V | 01.12.2026: arquivo lido e validado, sem 001 – processamento chegou à verificação de duplicidade (popup "Lines already processed with success": linha 3, RPS 37379, cliente 2632597, R$ 2.000,00, critério A, arquivo 34 linha 3, NF 226751 de 06.11.2026) | ✅ |
| T02 | Campos novos gravados | SE16 `ZSD_BR_NFSE_DATA` do arquivo do T01 | Linha 3: `PIS_DUE_AMT` 33,00, `COFINS_DUE_AMT` 152,00, `PIS_WHT_AMT` 13,00, `COFINS_WHT_AMT` 60,00; `CBS_WHT_AMT`/`IBS_WHT_AMT` 0 | Comprovado indiretamente: os 4 valores chegaram à NF 226834 (T06) | ✅ |
| T03 | Layout antigo rejeitado | Upload de uma planilha do modelo antigo | 001 "column J: expected PIS DEVIDO" | 01.12.2026 18:03: arquivo 145 "Emissão NFS novo formato v2.xlsm" (modelo antigo) – status E, 0 linhas, 001 "Excel layout differs from standard (column J: expected PIS DEVIDO)" | ✅ |
| T04 | Validação 007 com PIS/COFINS retido | Linha com retenções (IRRF + PIS + COFINS + CSLL + INSS) maiores que o valor do serviço | 007 com o total incluindo PIS/COFINS retido | Caso positivo ✅: NF 226834 (J1B3N, aba Total Values) – retenções ICOQ 60,00 + ICSQ 20,00 + IPSQ 13,00 + IIRW 30,00 = 123,00 < 2.000,00, sem 007, todas com WH marcado; PIS/COFINS devidos (ICON 152,00, IPSN 33,00) e ISSA 100,00 sem WH; Value / Total value 2.000,00. Caso negativo (retenções > valor → 007) ainda não executado | ⚠️ parcial |
| T05 | Validação 023 PIS/COFINS | Validate only sem o parâmetro `TAXTYP_PIS_WHT` | Aviso 023 "Tax type not configured for PIS (withheld)" | | |
| T06 | Linhas de imposto PIS/COFINS | Execução real da linha 3; export `J_1BNFSTX` | PIS devido (IPSN) 33,00 e COFINS devido (ICON) 152,00 **sem** Withholding Tax; PIS retido (IPSQ) 13,00 e COFINS retido (ICOQ) 60,00 **com** Withholding Tax / Tax Incl. in Net Value = X; CSLL, IRRF com X / X | NF 226834: IPSN 1,65% 33,00 e ICON 7,6% 152,00 sem flag; IPSQ 0,65% 13,00, ICOQ 3% 60,00, ICSQ 20,00, IIRW 30,00 com X / X; ISSA 5% 100,00 com domicílio SP 3550308 e tipo de serviço 01902 – **mesmos tipos de imposto da NF do SD 226744** | ✅ |
| T07 | Total da NF | Export `J_1BNFDOC` da NF do T06 | Total = 2.000,00 (comparar com OT12 se `SEND_CBS_IBS` ligado) | NF 226834: 2.000,00 (`SEND_CBS_IBS` desligado – sem linhas CBS/IBS) | ✅ |
| T08 | Texto de cabeçalho sem `HDR_TEXT_ID` | Parâmetro vazio; J1B3N | Descrição (coluna AJ) nas mensagens e no texto de cabeçalho | NF 226834, J1B3N aba Messages: descrição da coluna AJ em 11 mensagens manuais (M-0001 a M-0011) e no texto **C-0001 "Complementar"** (informações complementares), seguida dos textos das leis (I01, COFINS, PIS); textos do item 3/4/5 (ISS, COFINS, PIS) | ✅ |
| T09 | Texto de cabeçalho com `HDR_TEXT_ID` | Parâmetro preenchido; J1B3N | Descrição no texto de cabeçalho com o ID do parâmetro | Não aplicável – decisão de 01.12.2026: a descrição fica no texto **Complementar** (C-0001), com `HDR_TEXT_ID` vazio (OT7 encerrado) | N/A |
| T10 | Arquivo de saída CSV | Opção 3 com NF autorizada do T06 | Colunas 56 / 57 = 33,00 / 152,00 | | |

Evidências: exports `J_1BNFDOC` / `J_1BNFLIN` / `J_1BNFSTX` e SE16 `ZSD_BR_NFSE_DATA` na pasta *IT Unit test Documentation* do SharePoint.

**Observação do T01:** a linha 3 do arquivo novo tem o mesmo RPS (37379) de uma linha já criada com sucesso (arquivo 34, NF 226751) – a verificação de duplicidade (critério A, mensagem 017) funcionou. Para os testes T02, T06 e T07 com criação de NF, usar um RPS ainda não utilizado na coluna F (ou estornar a NF 226751 – NF cancelada não conta como duplicidade).

### Teste de 01.12.2026 – NF 226834 (versão 0.8)

Arquivos (SharePoint): `EXPORT_20261201_175613.xlsx` (cabeçalho), `EXPORT_20261201_175806.xlsx` (item), `EXPORT_20261201_175851.xlsx` (impostos), `EXPORT_20261201_175944.xlsx` (parceiro). NF criada às 17:54 por MARCONDESA, NF via BAPI = X, número 37435, **série 900**.

| Ponto | NF do SD 226744 | NF 226834 |
|---|---|---|
| Total da NF | = serviço | **2.000,00** ✅ |
| Parceiro | RE | **RE** ✅ |
| Service NF/NF-e / Municipal / natureza da operação | X / X / Prestação de serviço tributado pelo ISSQN | **X / X / Prestação de serviço tributado pelo ISSQN** ✅ |
| CFOP | 6933/AA | **5933/AA** ✅ |
| Lei ISS / situação ISS | I01 / T | **I01 / T** ✅ (antes I02 / A) |
| CBS/IBS do item | A01 / 000 / 000001 | **A01 / 000 / 000001** ✅ |
| Linhas de imposto | ICON, ICOQ, ICSQ, IIRW, IPSN, IPSQ, ISSA | **ICON, ICOQ, ICSQ, IIRW, IPSN, IPSQ, ISSA** ✅ |
| Flags das retenções (ICOQ, ICSQ, IIRW, IPSQ) | X / X | **X / X** ✅ |
| ISS: domicílio fiscal / tipo de serviço | SP 3550308 | **SP 3550308 / 01902** ✅ |
| Código NBS (item) | – | 01902 (código de serviço – fallback da `ZSD_BR_NBS_DETER`) |
| Código de recolhimento | 5952 / 1708 | vazio ⚠️ (parâmetro `COLLCODE` não cadastrado?) |
| Descrição do material | Auditorias PBA (PT) | 1XNK misc. extra costs ⚠️ (material 4083 sem texto em PT) |

Pendentes do roteiro: T04 (caso com erro 007), T05, T10.

**Observação do T08:** o texto C-0001 "Complementar" (informações complementares da NF) já traz a discriminação dos serviços com as quebras `|` da planilha, mais os textos legais. Isso pode atender ao `infCpl` sem a BAdI (open topic OT8) – confirmar no XML da NFS-e após o envio (J1BNFE).
