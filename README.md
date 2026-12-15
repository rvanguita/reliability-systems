# reliability-systems

Data for three radial distribution network test systems — **37, 85 and 137 nodes** —
with the inputs for reliability assessment and the resulting nodal reliability indices,
from research on multicriteria expansion planning of power distribution systems.

## Source

The workbooks come from the data of A. Tabares, G. Muñoz-Delgado, J. F. Franco,
J. M. Arroyo and J. Contreras, _An Enhanced Algebraic Approach for the Analytical
Reliability Assessment of Distribution Systems_ (IEEE Transactions on Power Systems,
2019, [doi:10.1109/TPWRS.2019.2892507](https://doi.org/10.1109/TPWRS.2019.2892507)).
The 37- and 85-node files are the original workbooks, unchanged. The 137-node file has
its sheets in a different order, and its Nodal reliability indexes sheet adds the
equations, the second set of indices and the relative differences described below.

## Repository contents

| File                        | Nodes | Substation nodes | Load nodes | Branches | Base voltage |
| --------------------------- | ----: | ---------------- | ---------- | -------: | -----------: |
| `37-Node System Data.xlsx`  |    37 | 1                | 2–37       |       36 |      13.2 kV |
| `85-Node System Data.xlsx`  |    85 | 101, 102         | 1–83       |       83 |      11.4 kV |
| `137-Node System Data.xlsx` |   137 | 201, 202         | 1–135      |      135 |      13.8 kV |

- **LICENSE** – MIT License.

## Spreadsheet structure

Seven sheets describe each system:

- **One-line diagram of the system** – the network topology as an image, with the
  substation and load nodes.
- **Peak Nodal Demands (kW)** – peak demand at each load node.
- **Numbers of customers per node** – customers at each load node.
- **Branch Lengths (km)** – each branch by its end nodes, with its length.
- **Interruption durations (h)** – for each branch, the interruption duration of
  repair-and-switching (RS) and switching-only (SO) events.
- **Other data** – base voltage (kV) and base power (MVA); three load levels, with
  loading factors of 70%, 83% and 100% and durations of 2,000, 5,760 and 1,000 h/year;
  and the failure rate (failures/year·km): 0.1 for the 37-node system and 0.2 for the
  other two.
- **Nodal reliability indexes** – for each node _i_, the interruption frequency Πᵢ
  (interruptions/year) and duration Γᵢ (h/year), for RS and SO events. In the 137-node
  file this sheet also shows the equations for these indices and for SAIFI, SAIDI, ASAI
  and EENS, a second set of indices and the relative difference between the two sets.

Each file also keeps eight auxiliary sheets from the original workbooks, most of them
named in Spanish: `d`, `Datos Líneas`, `Datos Líneas 2`, `Viento`, `Transformadores`,
`Distributed Generation`, `Nudos Candidatos` and `Hoja1`. They are identical in the
three files, as in every workbook of the original data, and describe none of the three
systems above. `Datos Líneas` and `Datos Líneas 2` list the 151 branches of the
138-node network in [DEP-TS-MDM](https://github.com/rvanguita/DEP-TS-MDM), numbered
differently (substations 201–203 instead of 136–138), with the existing conductor and
two alternatives. The other sheets hold planning data: substation transformers,
conventional and wind generation with their candidate nodes, demand and wind-speed
values for the 8,760 hours of a year, and tables over ten stages.

## Related repositories

- [DEP-TS-MDM](https://github.com/rvanguita/DEP-TS-MDM) – 24-, 54- and 138-node test
  systems for expansion planning.
- [induscon_2025](https://github.com/rvanguita/induscon_2025) – data for the article
  _Multicriteria-Based Expansion Planning in Distribution Systems_ (R. V. Anguita
  Junior, C. A. Castro, M. Lavorato), submitted to INDUSCON 2025.
- [Project overview](https://rvanguita.github.io/portfolio/projetos/otimizacao-eletrica/)
  (in Portuguese).

## License

Released under the [MIT License](LICENSE).

## Citation

If you use these data, please reference this repository:

> R. V. Anguita Junior. _reliability-systems: distribution test systems with reliability
> data_ [data set]. GitHub, 2026. https://github.com/rvanguita/reliability-systems

The workbooks come from Tabares et al. (2019); please cite that article as well:

> A. Tabares, G. Muñoz-Delgado, J. F. Franco, J. M. Arroyo and J. Contreras. An enhanced
> algebraic approach for the analytical reliability assessment of distribution systems.
> _IEEE Transactions on Power Systems_, 34(4):2870–2879, 2019.
> https://doi.org/10.1109/TPWRS.2019.2892507
