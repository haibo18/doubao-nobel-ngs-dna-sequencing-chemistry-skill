# Next-Generation DNA Sequencing Chemistry: Reversible-Terminator Sequencing-by-Synthesis and Massively Parallel Short-Read Arrays

- Date: 2026-12-07 13:11 (Asia/Shanghai)
- Field: Chemistry
- Status: Open — formal statement, NOT proved

## Background

Second-generation massively parallel DNA sequencing (NGS) turned genome sequencing from an expensive, slow technique confined to a few laboratories into a fast, low-cost routine tool that processes huge numbers of templates in parallel. Its chemical core is sequencing by synthesis (SBS): on DNA templates immobilized on a solid surface, a DNA polymerase incorporates fluorescently labeled reversible-terminator nucleotides round by round. Each round incorporates one identifiable base; after imaging reads the fluorescent signal, the terminator is removed and deprotected before the next round. Many short reads extend in parallel on a clonal array and are later aligned and assembled into a whole-genome sequence by bioinformatics.

Key people and milestones (verified from public sources):

- Shankar Balasubramanian (Herchel Smith Professor of Medicinal Chemistry, Yusuf Hamied Department of Chemistry, University of Cambridge; senior group leader, CRUK Cambridge Institute) and David Klenerman (Department of Chemistry, University of Cambridge) used fluorescently labeled nucleotides in the mid-1990s to observe polymerase synthesis on immobilized templates at the single-molecule level. In summer 1997, in the laboratory and over a pub discussion, they formed the concept of solid-phase reversible terminators, clonal arrays and parallel short-read SBS.
- Pascal Mayer developed the initial colony-based massively parallel sequencing-by-synthesis approach in Geneva (Glaxo-Wellcome, the Serono institutes, and the spin-off Manteia Predictive Medicine, where he was Chief Scientific Officer); in 2004 Manteia and its intellectual property were acquired by Solexa.
- Balasubramanian and Klenerman co-founded Solexa to productize the technology; Illumina acquired Solexa in 2007, giving the Solexa-Illumina NGS system.
- A parallel route is nanopore sequencing: Hagan Bayley (Professor of Chemical Biology, Department of Chemistry, University of Oxford) co-founded Oxford Nanopore Technologies in 2005; early academic IP involved Dan Branton, David Deamer, Mark Akeson and others. Nanopores identify bases and polymers passing through the pore from changes in trans-pore ionic current, providing a long-read single-molecule route. The main line of this topic is SBS chemistry; nanopore is recorded only as a comparison route.

Public recognition received (this does not mean a Nobel Prize has been awarded):

- 2023 Clarivate Citation Laureate in Chemistry (Balasubramanian, Klenerman).
- 2020 Millennium Technology Prize (awarded 2021-05-18; Balasubramanian, Klenerman).
- 2022 Breakthrough Prize in Life Sciences (announced 2021-09-09; Balasubramanian, Klenerman, Mayer).
- 2024 Canada Gairdner International Award (Balasubramanian, Klenerman, Mayer).
- 2026 Wolf Prize in Chemistry (Klenerman, Mayer, Balasubramanian), cited for developing impactful, low-cost, large-scale DNA sequencing methods for genomic medicine.
- Honors: Balasubramanian was knighted in the 2017 New Year Honours and received the Royal Society Royal Medal in 2018; Klenerman was knighted in the 2019 New Year Honours.

## Proposition

This repository registers the topic as an open goal, not a completed proof. The formalizable core question is whether, on a solid-phase clonal array, the round-by-round incorporation, imaging and deprotection cycle of reversible-terminator nucleotides can reliably distinguish the four bases under given read-length, throughput and error-rate constraints, and support whole-genome alignment and assembly. The current Topic.lean provides only an open-proposal skeleton (candidateStatement : Prop := True); the proof is marked sorry and has not been compiled and verified against Mathlib in the cloud runtime.

## Expected Contribution

If the chemistry and instrumentation mature further, expected value includes lower-cost, higher-throughput and longer-read genome sequencing; molecular diagnosis of inherited disease, cancer and infectious disease; chemical decoding of epigenetically modified bases and nucleic-acid secondary structures; and scaled applications in population genomics, precision medicine, and agricultural and pathogen genomics.

## Limits and Risks

- Evidence boundary: the above compiles public research heat, milestone papers and existing award records. It is not a prize prediction and does not represent original research produced by this repository.
- Disciplinary attribution is disputed: sequencing spans chemistry (nucleotides, fluorescent labeling, reversible-terminator chemistry), instrument engineering, molecular biology and bioinformatics; the prize could be assigned to Chemistry or to Physiology or Medicine.
- The technology is an integrated product of many teams and institutions: SBS chemistry, clonal amplification, optical imaging, base-calling algorithms and commercialization belong to different contributors; the three-person laureate combination is uncertain.
- It sits adjacent to already-awarded methodologies: sequencing and the polymerase chain reaction have previously received Chemistry prizes; whether the committee awards the sequencing direction again cannot be inferred from public material.
- Nanopore and SBS are routes based on different physical-chemical principles; this repository makes no independent laureate claim for nanopore.

## References

- University of Cambridge, Journeys of discovery: Shankar Balasubramanian, David Klenerman and rapid genome sequencing: https://www.cam.ac.uk/stories/journeysofdiscovery-rapidgenomesequencing
- Gairdner Foundation, 2024 Canada Gairdner Award Winners (Balasubramanian, Klenerman, Mayer; Solexa-Illumina NGS): https://www.gairdner.org/resource-hub/2024-canada-gairdner-award-winners-announced
- Gairdner Foundation, Shankar Balasubramanian winner profile: https://www.gairdner.org/winner/shankar-balasubramanian
- Millennium Technology Prize, 2020 award to Balasubramanian and Klenerman: https://millenniumprize.org/news-articles/news/dna-sequencing-pioneers-win-the-2020-millennium-technology-prize/
- Wolf Foundation, 2026 Wolf Prize in Chemistry (Klenerman, Mayer, Balasubramanian): https://wolffund.org.il/category/%D7%A0%D7%95%D7%A9%D7%90/%D7%9B%D7%99%D7%9E%D7%99%D7%94/
- CORDIS/ERC, Five EU-backed researchers win the 2026 Wolf Prize (Chemistry: Balasubramanian, Klenerman, Mayer): https://www.cordis.europa.eu/article/id/467872-five-eu-backed-researchers-win-the-2026-wolf-prize
- Illumina, History of Illumina Sequencing and Solexa Technology: https://www.illumina.com/science/technology/next-generation-sequencing/illumina-sequencing-history.html
- University of Oxford, Hagan Bayley Buchanan Medal (founding Oxford Nanopore): https://www.ox.ac.uk/news/2023-08-30-oxford-scientists-honoured-four-royal-society-awards
- Oxford Nanopore Technologies, Company history: https://nanoporetech.com/about-us/history

## Repository Structure

- README.md: Chinese abstract (this file's Chinese counterpart).
- README.en.md: English version aligned section by section with the Chinese file.
- Topic.lean: Lean 4 open-proposal skeleton (namespace NobelDaily).
- lakefile.toml: Lake project configuration; library name NobelDaily.
- lean-toolchain: toolchain version leanprover/lean4:v4.37.0-rc1.
- .gitignore: ignores build artifacts.
- CHANGELOG.md: version changelog (bilingual).

## Honesty Boundary and License

- Nobel-worthy status is a topic selection based on public heat, influence and existing milestones; it is not a prize prediction and does not represent original research.
- The cloud runtime has no Lean toolchain or Mathlib cache; lake build is not guaranteed to pass. The sorry in Topic.lean does not mean a proof is complete.
- This repository stores or commits no credentials, tokens or passwords.
- License: Apache-2.0.
