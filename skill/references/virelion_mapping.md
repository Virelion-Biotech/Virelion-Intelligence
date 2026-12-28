# Virelion module mapping

Mappings are configuration-backed. A finding may map to one or more modules. Mapping is an analytical recommendation, not evidence that a module already implements the capability.

| Module | Typical signals |
|---|---|
| CardiAtlas | cardiac omics, disease atlases, MI datasets, delivery-platform records, product/regulatory and market-access metadata |
| CardiBench | datasets, benchmarks, ML comparisons |
| CardiEval | evaluation, reproducibility, model validation, independent regulatory/reimbursement/launch milestone reporting |
| ElectroTrace | ECG and electrophysiology signals |
| MyoTrace | cardiomyocyte maturation and phenotype tracking |
| OptiCell | iPSC/cell quality and maturation |
| CardiLearn | cardiac ML and representation learning |
| CardiSim | simulation, mechanistic or engineering models, delivery-exposure scenario inputs (not measured tissue exposure) |
| CardiTrace | longitudinal cardiac phenotyping |
| CardiBridge | multimodal data integration |\n| CardiTherapy | intervention contracts, payload and delivery-procedure metadata |\n| CardiEP | electrophysiological outcomes and EP model inputs |\n| CardiMech | structural/mechanical response and tissue remodelling |
| HeartTwin | multimodal cardiac modeling, heterogeneous myocardial exposure fields, and patient-specific digital-twin concepts |

Every mapping should include the matched domains and a rationale. The underlying paper/dataset evidence remains authoritative; the mapping is Virelion analysis.

## New intelligence domains

- `cardiac_delivery`: catheter/procedure platforms, routes, target tissues and
  cell populations, imaging guidance, spatial distribution, tissue coverage,
  retention, procedural safety and payload-specific compatibility. Map delivery
  hardware separately from the payload/product.
- `cardiac_gene_therapy`: genetic targets, vector or RNA payloads, target cells,
  expression/transduction and extrahepatic delivery. Do not infer a disclosed
  payload when the source withholds it.
- `cardiac_market_access`: regulatory consultation, submission preparation,
  application submission, authorization, reimbursement, commercial launch and
  post-market evidence. These are independent milestones, not a composite
  maturity score.

A company announcement belongs in a company-reported evidence tier unless
independently verified. Preclinical programme entry, trial enrolment, regulatory
submission, authorization, reimbursement and therapeutic efficacy must remain
separate facts. Route programme signals to CardiAtlas for source-linked records,
CardiTherapy for procedure contracts, CardiEval for clinical/market-access
evidence, and HeartTwin/EP/mechanics stacks for validated downstream response
questions.
