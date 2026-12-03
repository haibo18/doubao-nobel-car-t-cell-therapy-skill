# CAR-T chimeric antigen receptor T-cell therapy: engineered autologous T cells targeting tumor antigens

- Date: 2026-12-04 00:09 (Asia/Shanghai)
- Field: Physiology or Medicine
- Status: Open — formal statement, NOT proved

## Background

CAR-T (Chimeric Antigen Receptor T-cell) therapy is a form of cellular immunotherapy: T cells are isolated from the patient, engineered ex vivo to carry a chimeric antigen receptor (CAR) that recognizes a surface antigen on tumor cells, expanded, and reinfused to clear target-antigen-positive tumor cells. It is often called a “living cell drug”.

Verified historical outline:

- In 1989, Zelig Eshhar at the Weizmann Institute (Israel) first proposed the CAR concept (early name “T-body”), mounting antibody-derived recognition molecules onto T-cell receptors.
- First-generation CARs carried only the T-cell receptor intracellular signaling domain and showed weak T-cell expansion and poor durable response. In the 1990s, Michel Sadelain (then at Memorial Sloan Kettering Cancer Center, later at Columbia University) designed and produced second-generation chimeric receptors incorporating the CD28 costimulatory molecule, and pioneered the use of retroviral vectors for genetic engineering of mammalian cells.
- The team of Carl June (Perelman School of Medicine, University of Pennsylvania) advanced CD19 CAR-T into clinical translation.
- In 2012, Emily Whitehead became the first child with acute lymphoblastic leukemia (ALL) treated with CD19 CAR-T and has remained disease-free long term, becoming a landmark clinical case for the technology.
- On 2017-08-30, the US FDA approved the first autologous CAR-T therapy, tisagenlecleucel (Kymriah, formerly CTL019, Novartis), for patients up to age 25 with relapsed or refractory B-cell precursor ALL; on 2018-05-01, its second indication, relapsed or refractory diffuse large B-cell lymphoma (DLBCL) in adults, was approved.
- A second product, Yescarta (axicabtagene ciloleucel, Kite Pharma), was approved in 2017 for adults with relapsed or refractory large B-cell lymphoma; it was the first CAR-T approved for non-Hodgkin lymphoma.
- As of 2024, the FDA had approved multiple CAR-T products covering hematologic malignancies including B-cell ALL, large B-cell lymphoma, follicular lymphoma, mantle-cell lymphoma, chronic lymphocytic leukemia, and multiple myeloma; research continues toward solid tumors and autoimmune diseases.

Honors and recognition (public sources): Sadelain has received the Cancer Research Institute’s Cole Award, the Passano Award (Johns Hopkins University), the Pasteur-Weizmann/Servier International Prize, and the French Academy of Sciences medal, among others, and is an elected member of the US National Academy of Medicine, the American Academy of Arts and Sciences, and the French Académie Nationale de Médecine. As of this repository’s creation, the CAR-T field has not yet been awarded the Nobel Prize in Physiology or Medicine.

## Proposition

Core open problem: given a target antigen and a CAR architecture (extracellular recognition domain, transmembrane domain, costimulatory-domain combination), how should the receptor and manufacturing protocol be designed so that reinfused CAR-T cells sustain long-term antitumor response in the patient while keeping cytokine release syndrome (CRS) and neurotoxicity within a manageable range.

Formal placeholder (plain text, no unproven mathematical conclusion):

- Target specificity: the CAR recognizes only antigen-positive cells with low cross-reactivity to normal tissue.
- Persistence: CAR-T cells expand in vivo and maintain effector/memory states.
- Safety: the severity and duration of CRS and neurotoxicity remain controllable.

The `Topic.lean` file records this open problem only as a `True` placeholder; `sorry` means the proof goal is not completed.

## Expected Contribution

If the underlying mechanisms and design questions are further clarified, possible outcomes include:

- More predictable receptor design rules improving response rates and long-term disease-free survival in hematologic malignancies;
- More controllable toxicity pathways reducing the incidence of severe CRS and neurotoxicity;
- An engineering basis for expansion into new indications such as solid tumors and autoimmune diseases;
- Methodological accumulation at the intersection of T-cell engineering, gene delivery, and tumor immunology.

## Limits and Risks

- Current efficacy evidence comes mainly from hematologic malignancies; solid tumors remain constrained by target selection, antigen heterogeneity, and the immunosuppressive microenvironment, and breakthroughs are still under study.
- Severe adverse events such as CRS and neurotoxicity are the main safety risks; approved product labels typically carry boxed warnings and a risk evaluation and mitigation strategy (REMS).
- Individualized autologous manufacturing time, cost, and production quality control remain practical constraints on scaled use.
- This repository only reviews the public research landscape and open problems; it does not constitute a clinical conclusion about the efficacy, safety, or prognosis of any specific product.

## References

- Kejidao Bao (Science Herald): the first CAR-T therapy approved (Kymriah, 2017-08-30). http://m.toutiao.com/group/6496712610874917390/
- Baike: CAR-T definition, history, and approved indications. https://m.baike.com/wiki/CAR-T/7441772045056786484
- China Pharmaceutical News: approval of Kymriah and Yescarta, CRS and neurotoxicity risks, and REMS. http://m.toutiao.com/group/6711118906364264968/
- ShanghaiTech University: profile and honors of Michel Sadelain (Columbia University / Memorial Sloan Kettering). https://www.shanghaitech.edu.cn/2026/1105/c15106a1129595/page.htm
- Harvard Business School case: origins of Eshhar’s “T-body” and Sadelain’s second-generation CD28 costimulatory receptor. https://www.hbs.edu/ris/Publication%20Files/21-035_32441a87-a6c1-42e5-a6ab-ddd81d3b0e48.pdf
- Kepu China: the 2012 first pediatric ALL case of Emily Whitehead and globally approved indications. https://www.kepuchina.cn/article/articleinfo?ar_id=762971
- Fujian Cancer Hospital: public report on CAR-T expansion from hematologic malignancies to solid tumors. https://www.fjzl.com.cn/xwzx/202611/t20261127_20808.htm

## Repository Structure

- `README.md`: Chinese abstract (this file’s counterpart).
- `README.en.md`: English abstract aligned section by section with the Chinese version.
- `Topic.lean`: Lean 4 open-proposition stub (`sorry`, proof not completed).
- `lakefile.toml`: Lake project configuration, library name `NobelDaily`.
- `lean-toolchain`: pinned Lean toolchain version.
- `.gitignore`: ignores build artifacts.
- `CHANGELOG.md`: version change log.

## Honesty Boundary and License

“Nobel-track candidate” is a topic selection based on public research visibility, impact, and existing recognition; it does not predict any Nobel Prize outcome, nor does this repository claim original research results or clinical conclusions. The cloud runtime has no Lean toolchain or Mathlib cache installed, so `lake build` is not guaranteed to pass; `sorry` does not represent a completed proof. This repository contains no credentials, tokens, or passwords, and none should be written into files or commit messages.

Code and text in this repository are released under the Apache-2.0 license; cited literature and product names remain the property of their respective rights holders.
