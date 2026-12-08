# SpoolDatabase

**Quanto pesa o carretel vazio?** Uma base de referência para estimar quanto filamento ainda resta no rolo.

[Português](#português) · [English](#english) · [Baixar CSV / Download CSV](spool-database.csv) · [Fontes e licenças / Sources and licenses](SOURCES.md)

## Português

O peso indicado pela balança inclui o filamento **e** o carretel. O SpoolDatabase reúne taras de fontes públicas e medições cadastradas manualmente, organiza os registros e publica uma lista única em CSV.

> **Filamento restante = peso total na balança − peso do carretel vazio**
>
> Exemplo: um rolo pesando 519 g, com carretel vazio de 116 g, contém aproximadamente **403 g de filamento**. Os valores deste exemplo são ilustrativos.

### Acessar a base

- **[Visualizar ou baixar o CSV](spool-database.csv)** — pode ser usado no Excel, LibreOffice, scripts ou sistemas de estoque.
- **[Histórico das atualizações](https://github.com/averaldofh/SpoolDatabase/commits/main/spool-database.csv)** — compare o que mudou entre versões.
- **[Sugerir uma medição ou correção](https://github.com/averaldofh/SpoolDatabase/issues/new)** — ajude a identificar modelos ainda ausentes.

Formato: CSV separado por vírgulas, codificado em UTF-8 com BOM. **Todos os pesos e capacidades estão em gramas.** Células vazias significam informação desconhecida; não significam zero. Campos com múltiplos valores usam ` | ` como separador.

### O que há em cada linha

| Coluna | Conteúdo |
| --- | --- |
| `brand` | Marca ou fabricante do carretel. |
| `name` | Nome de referência do modelo ou grupo. |
| `aliases` | Outros nomes preservados após o agrupamento. |
| `tare_g` | Peso informado do carretel vazio. |
| `minimum_g`, `maximum_g` | Limites quando a fonte informa uma faixa, em vez de um peso único. |
| `capacity_g` | Capacidade nominal de filamento, quando conhecida. Não é o saldo atual de um rolo. |
| `spool_type` | `plastic`, `cardboard`, `metal`, `refill` ou `other` quando o tipo é desconhecido. |
| `materials` | Materiais de filamento associados ao registro, como PLA e PETG. |
| `examples` | Exemplos de nomes de filamentos na fonte original. Não são identificadores garantidos do carretel. |
| `source` | Origem dos dados, inclusive cadastros manuais. |
| `source_urls` | Links para as fontes e referências. |
| `license` | Licença aplicável à fonte de cada registro. |
| `confidence` | Classificação de referência: `high`, `medium` ou `low`. Não equivale a uma certificação. |

### Como os registros são agrupados

Uma fonte pode repetir o mesmo carretel para cada cor de filamento. Quando **marca normalizada, tipo conhecido, capacidade e tara** coincidem, os registros são reunidos; os nomes alternativos, materiais e referências são preservados.

Pesos diferentes e faixas de peso permanecem separados. Modelos de tipo desconhecido e medições manuais também preservam a identidade do modelo. Um agrupamento indica características equivalentes nos dados disponíveis; **não comprova que os carretéis sejam fisicamente idênticos**.

### Atualização semanal

Uma rotina no homelab do mantenedor publica a exportação **às segundas-feiras, às 04h de Manaus (08h UTC)**. As fontes são consultadas em segundo plano a cada sete dias. Se uma fonte estiver indisponível, sua última versão válida é mantida. Um novo commit só é criado quando o CSV muda; portanto, nem toda semana terá um commit.

A exportação inclui apenas informações de referência dos carretéis. Não contém saldos de estoque, preços de compra, pedidos, clientes ou credenciais.

### Como contribuir

Abra uma issue com o máximo possível destas informações:

- Marca, linha e modelo físico do carretel.
- Capacidade nominal e material de construção: plástico, papelão etc.
- Peso do carretel **vazio**, medido em gramas.
- Foto, dimensões, época da compra ou referência que ajude a distinguir versões.

Indique se o peso inclui etiqueta, fita, presilhas ou resíduos. Fabricantes podem trocar o carretel sem alterar o nome do filamento. As sugestões são revisadas manualmente; issues não são importadas automaticamente.

### Antes de usar uma tara

Compare o modelo com o carretel que está na sua mão. Tara sugerida é uma referência; pesar seu próprio carretel vazio é a forma mais confiável de calibrar o estoque. Uma faixa é mantida como faixa, sem calcular uma média artificial. Diferenças de fabricação, acessórios e resíduos afetam a medição.

### Fontes e licenças

**Rabeekit** — [base original](https://github.com/rabeekit/filament-spool-weight-data), CC BY 4.0. **SpoolmanDB** — [base original](https://github.com/Donkie/SpoolmanDB), MIT. A base também inclui medições manuais do mantenedor, identificadas separadamente.

A normalização e conversão para CSV não substituem as licenças originais. Veja atribuições, alterações realizadas e termos em **[SOURCES.md](SOURCES.md)**. Não há uma licença única aplicada indiscriminadamente a todas as fontes.

---

## English

**How much does an empty filament spool weigh?** SpoolDatabase brings together public tare datasets and manually registered measurements in one consolidated CSV, helping estimate the filament remaining on a spool.

> **Remaining filament = gross weight on the scale − empty spool weight**
>
> Example: a 519 g spool with a 116 g empty-spool tare contains approximately **403 g of filament**. These figures are illustrative.

### Get the data

- **[View or download the CSV](spool-database.csv)** — suitable for Excel, LibreOffice, scripts and inventory applications.
- **[Update history](https://github.com/averaldofh/SpoolDatabase/commits/main/spool-database.csv)** — compare published versions.
- **[Suggest a measurement or correction](https://github.com/averaldofh/SpoolDatabase/issues/new)** — help identify missing models.

The file is comma-separated CSV, encoded as UTF-8 with BOM. **All weights and capacities are in grams.** Empty cells mean unknown, not zero. Multi-value fields use ` | ` as a separator.

### Columns

| Column | Meaning |
| --- | --- |
| `brand` | Spool brand or manufacturer. |
| `name` | Reference model or group name. |
| `aliases` | Alternative names preserved during grouping. |
| `tare_g` | Reported empty spool weight. |
| `minimum_g`, `maximum_g` | Bounds when a source reports a range rather than an exact weight. |
| `capacity_g` | Nominal filament capacity, when known; not a spool's remaining inventory. |
| `spool_type` | `plastic`, `cardboard`, `metal`, `refill`, or `other` when unknown. |
| `materials` | Associated filament materials, such as PLA and PETG. |
| `examples` | Example filament names from the original source; not guaranteed spool identifiers. |
| `source` | Data origin, including manual registrations. |
| `source_urls` | Original source and reference links. |
| `license` | Source-specific license information. |
| `confidence` | Reference classification: `high`, `medium` or `low`; not a certification. |

### Grouping and reliability

Some datasets repeat a spool for every filament color. Entries with the same **normalized brand, known physical type, capacity and tare** are grouped, retaining aliases, material lines and reference links. Different weights and ranges remain separate. Entries with unknown physical types and manual measurements retain their model identity.

A group means that available characteristics match; **it does not establish that every spool is physically identical**. Manufacturers may change spool construction without renaming the filament. Compare the actual spool before using a suggested tare. Measuring your own empty spool is the most reliable calibration. Weight ranges are preserved, without inventing midpoint values.

### Weekly updates

A job on the maintainer's homelab publishes the export **every Monday at 08:00 UTC (04:00 in Manaus)**. Upstream sources refresh in the background every seven days. If a source is unavailable, its last valid dataset is retained. A commit is created only when the CSV changes, so a week without a commit does not necessarily mean the job failed.

Only spool reference fields are exported. Inventory balances, purchase prices, orders, customer information and credentials are excluded.

### Contributing

Open an issue with the brand, filament line, physical spool model, nominal capacity, construction material and measured empty weight in grams. Photos, dimensions and purchase dates help distinguish revisions. Mention whether labels, tape, clips or residue are included. Contributions are reviewed manually; issues are not automatically imported.

### Sources and licenses

**Rabeekit** — [original dataset](https://github.com/rabeekit/filament-spool-weight-data), CC BY 4.0. **SpoolmanDB** — [original dataset](https://github.com/Donkie/SpoolmanDB), MIT. Separately identified manual measurements are also included.

Normalization and CSV conversion do not replace upstream licenses. See **[SOURCES.md](SOURCES.md)** for attribution, transformations and applicable terms. No blanket license overrides the individual sources.
