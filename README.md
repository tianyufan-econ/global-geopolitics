# Global Geopolitical Events Database

**Version 1.1 · December 2026**

The Global Geopolitical Events (GGE) Database compiles 833,480 major bilateral political events between all 193 UN member states from 1950 to 2024. Using large language models to systematically identify, classify, and score events, we construct dynamic measures of bilateral geopolitical alignment that capture the timing and intensity of international relationships.

---

## This Release

Both downloads cover **18,528 country pairs from 1950 to 2024**. Each ZIP contains one UTF-8 CSV with 1,389,600 rows, one per unordered country pair and year. Use R, Python, or Stata to read the full panel, which exceeds Excel's row limit.

- **[Alignment by event type and overall (December 2026, 39 MB)](./Geopolitical_Scores/dyad_geopolitical_scores_by_type.zip)** includes dynamic scores and annual counts for the four groups in *Geopolitical Barriers to Globalization* and for all events combined.
- **[Aggregate panel (December 2026, 28 MB)](./Geopolitical_Scores/dyad_geopolitical_scores.zip)** includes static, dynamic, and moving-average scores and auxiliary variables.
- **Codebook** · [PDF](./Geopolitical_Scores/codebook.pdf) · [Markdown](./Geopolitical_Scores/codebook.md)

| Type | Event coverage | Events |
|:---|:---|---:|
| A | Economic relations | 183,832 |
| B | Diplomatic and political relations | 324,513 |
| CD | Security and defense, legal and territorial issues, and movement across borders | 118,262 |
| EF | Multilateral governance and other significant events | 206,873 |

Each type has its own event history and updating weights. For example, `geo_score_dyn_catA` measures economic alignment and `number_of_events_catA` counts economic events that year. The four counts sum to `number_of_events`. The four scores do not generally sum to `geo_score_dyn`.

**Version note.** Both files use the same 833,480 events as the trade paper. The updated aggregate file replaces the June 2026 download under the same filename and keeps all ten columns. It corrects five placeholder records and excludes 43 records with incomplete CAMEO coding. Overall dynamic scores and annual counts are identical across both downloads.

---

## Citation

If you use data from this database, please cite:

> Tianyu Fan (2025). "Measuring Geopolitical Alignment and Economic Growth." [[arXiv]](https://arxiv.org/abs/2507.04833)
>
> Tianyu Fan, Mai Wo, and Wei Xiang (2025). "Geopolitical Barriers to Globalization." [[arXiv]](https://arxiv.org/abs/2509.12084)

### BibTeX

```bibtex
@unpublished{fan2025geopolitical,
  author = {Fan, Tianyu},
  title  = {Measuring Geopolitical Alignment and Economic Growth},
  year   = {2025},
  note   = {arXiv:2507.04833}
}

@unpublished{fanwoxiang2025barriers,
  author = {Fan, Tianyu and Wo, Mai and Xiang, Wei},
  title  = {Geopolitical Barriers to Globalization},
  year   = {2025},
  note   = {arXiv:2509.12084}
}
```

---

## Forthcoming Releases

Additional data releases are planned alongside future companion papers:

- Complete event-level records with CAMEO classifications and Goldstein scores

For access to additional data, please contact Tianyu Fan (tianyufan.econ@gmail.com).

---

## Methodology

**Event compilation.** A large language model (Gemini 2.5 Pro) follows a structured 5-step prompt for each country-pair-year: (1) verify historical political entities, (2) search across six event domains, (3) classify each event by category and assign CAMEO and Goldstein codes, (4) assess the overall annual relationship, and (5) output a validated JSON record. Events span six top-level domains -- Economic Relations, Diplomatic and Political, Security and Defense, Legal/Territorial/Movement, Multilateral Governance, and Other -- with 23 subcategories.

**Event coding.** Each event is coded using the CAMEO (Conflict and Mediation Event Observations) framework with 20 root codes across four quad classes (Verbal Cooperation, Material Cooperation, Verbal Conflict, Material Conflict), and assigned a Goldstein Scale score ranging from -10 (maximum conflict) to +10 (maximum cooperation).

**Score construction.** The yearly static score averages all Goldstein scores for a dyad-year, normalized to [-1, +1]. The dynamic score incorporates relationship persistence via an exponential decay model: new events update the score in proportion to their share of the effective cumulative event stock, while years without events see both the score and event stock depreciate at rate 0.3. See the [codebook](./Geopolitical_Scores/codebook.pdf) for full equations and variable definitions.

---

## References

**Tianyu Fan (2025).** "Measuring Geopolitical Alignment and Economic Growth." [[arXiv]](https://arxiv.org/abs/2507.04833)

**Tianyu Fan, Mai Wo, and Wei Xiang (2025).** "Geopolitical Barriers to Globalization." [[arXiv]](https://arxiv.org/abs/2509.12084)

**Tianyu Fan, Jizhou Liu, and Wei Xiang (2026).** "The Structure of International Order, 1950--2024." *Coming soon.*
