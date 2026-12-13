<!-- atualizado: 12/12/2026 - 23:00:29 -->

<h1 align="center">📊 DATASUS - SIASUS</h1>

<p align="center">
  <a href="https://github.com/MiguelReisB/SIASUS-DATASUS/actions/workflows/sync-datasus.yml"><img alt="GitHub Actions" src="https://img.shields.io/github/actions/workflow/status/MiguelReisB/SIASUS-DATASUS/sync-datasus.yml?label=GitHub%20Actions&amp;logo=githubactions&amp;style=for-the-badge&amp;logoColor=white"></a>
  <img alt="Última atualização" src="https://img.shields.io/static/v1?label=%C3%9Altima%20atualiza%C3%A7%C3%A3o&amp;message=12%2F12%2F2026%20-%2023%3A00%3A29&amp;style=for-the-badge&amp;color=blue">
</p>

Espelho **não oficial** dos arquivos do **Sistema de Informações Ambulatoriais do SUS (SIA)**, atualizado automaticamente todos os dias.

Evolução do [RenatoKR/SIASUS](https://github.com/RenatoKR/SIASUS), de onde vêm a ideia e a base do projeto, com duas diferenças:

- **Mais completo:** além do BPA e do BDSIA, traz também **FPO**, **APAC** e **RAAS**.
- **Mais leve:** os arquivos ficam nas [Releases](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/tag/arquivos), fora do histórico do Git, então clonar o repositório é rápido.

Fonte oficial: `ftp://ftp.datasus.gov.br/siasus/`

## Como baixar

**Um arquivo:** clique no nome nas tabelas abaixo ou abra o [Release](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/tag/arquivos).

> Os itens *Source code* do Release **não** contêm os arquivos do DATASUS. Pode desconsiderar.

**Tudo de uma vez, no Windows (PowerShell):**

```powershell
mkdir DATASUS; cd DATASUS
$ProgressPreference = 'SilentlyContinue'
$r = irm https://api.github.com/repos/MiguelReisB/SIASUS-DATASUS/releases/tags/arquivos
irm "$($r.assets_url)?per_page=100" | ForEach-Object { iwr $_.browser_download_url -OutFile $_.name -UseBasicParsing }
```

**Linux ou Mac:**

```bash
mkdir DATASUS && cd DATASUS
url=$(curl -s https://api.github.com/repos/MiguelReisB/SIASUS-DATASUS/releases/tags/arquivos | grep -o '"assets_url": *"[^"]*"' | cut -d'"' -f4)
curl -s "$url?per_page=100" | grep -o '"browser_download_url": *"[^"]*"' | cut -d'"' -f4 | xargs -n1 curl -LO
```

**Com o [GitHub CLI](https://cli.github.com) (após `gh auth login`):**

```bash
gh release download arquivos --repo MiguelReisB/SIASUS-DATASUS --dir DATASUS
```

## 📦 BPA - Boletim de Produção Ambulatorial

| Arquivo | Tamanho | Data no DATASUS |
|---|---|---|
| [BPAMAG0501.exe](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/BPAMAG0501.exe) | 7.4 MB | 25/11/2026 |
| [BPA_LEIAME.txt](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/BPA_LEIAME.txt) | 67 KB | 25/11/2026 |

## 📋 APAC - Autorização de Procedimentos de Alta Complexidade

| Arquivo | Tamanho | Data no DATASUS |
|---|---|---|
| [APACMAG_0404.exe](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/APACMAG_0404.exe) | 2.0 MB | 23/11/2026 |
| [LERNOTAS.TXT](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/LERNOTAS.TXT) | 97 KB | 23/11/2026 |
| [layout_Exportacao_APAC.pdf](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/layout_Exportacao_APAC.pdf) | 416 KB | 09/07/2026 |

## Outros arquivos no Release

| Arquivo | Tamanho | Data no DATASUS |
|---|---|---|
| [versaominima.txt](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/versaominima.txt) | 2 KB |  |
| [SIA0610.exe](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/SIA0610.exe) | 7.2 MB |  |
| [raas_lerNotas.txt](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/raas_lerNotas.txt) | 21 KB |  |
| [raas_leiame.txt](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/raas_leiame.txt) | 6 KB |  |
| [RAAS3_SETUP_0300.exe](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/RAAS3_SETUP_0300.exe) | 31.5 MB |  |
| [RAAS3_ATUALIZA_0303.exe](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/RAAS3_ATUALIZA_0303.exe) | 4.4 MB |  |
| [procedimentosAjustesHabilitacoes160126.xls](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/procedimentosAjustesHabilitacoes160126.xls) | 84 KB |  |
| [Layout_Exportacao_RAAS.pdf](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/Layout_Exportacao_RAAS.pdf) | 67 KB |  |
| [INSTSIA0200.exe](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/INSTSIA0200.exe) | 2.0 MB |  |
| [INSTALA.TXT](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/INSTALA.TXT) | 5 KB |  |
| [FPOMAG_Instalador_0100.exe](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/FPOMAG_Instalador_0100.exe) | 6.1 MB |  |
| [FPOMAG_Atualiza_0308.exe](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/FPOMAG_Atualiza_0308.exe) | 3.5 MB |  |
| [FPO_Leiame.txt](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/FPO_Leiame.txt) | 72 KB |  |
| [bdsia_LERNOTAS.TXT](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/bdsia_LERNOTAS.TXT) | 178 KB |  |
| [BDSIA202611a.exe](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/BDSIA202611a.exe) | 9.7 MB |  |
| [BDSIA202610b.exe](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/BDSIA202610b.exe) | 9.9 MB |  |
| [BDSIA202609c.exe](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/BDSIA202609c.exe) | 9.7 MB |  |
| [BDSIA202608c.exe](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/BDSIA202608c.exe) | 9.3 MB |  |
| [BDSIA202607c.exe](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/BDSIA202607c.exe) | 9.4 MB |  |
| [BDSIA202606c.exe](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/BDSIA202606c.exe) | 9.1 MB |  |
| [BDNOTAS.TXT](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/BDNOTAS.TXT) | 61 KB |  |
| [apac_LERNOTAS.TXT](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/apac_LERNOTAS.TXT) | 97 KB |  |

## Créditos

- Ideia e base do projeto: [RenatoKR/SIASUS](https://github.com/RenatoKR/SIASUS).
- Tabela Unificada de Procedimentos: [RenatoKR/SIGTAP](https://github.com/RenatoKR/SIGTAP), outro espelho não oficial.
- Arquivos: Ministério da Saúde / DATASUS.

## Dados públicos

Os arquivos são públicos e mantidos pelo Ministério da Saúde. Este repositório apenas facilita o acesso para download.

---

Última atualização dos arquivos: **12/12/2026 - 23:00:29** (Brasília)
