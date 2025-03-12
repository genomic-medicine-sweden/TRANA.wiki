## Meeting 2025-03-12
Attending: Samuel, Ryan, Sofia, Ida, Mårten, Frans

Sofia har jobbat med att göra om moduler
coordinate around all the problems that are produced when the nf-core template merge is coming. 
 - Nice to do the name change at the same time. TACO 
 - Tag a 0.2 (or whatever is the next release) for ryans PR. After that Samuel will merge his.
 - Sofia created emu_abundance to nf-core. So that it can be fetched by others. 
 - Ryan added things like versioning to local scripts, structural things, adaptations to make it easier for others to work with e.t.c . Has a major PR waiting.  

Discussion regarding what kind of merge we should use. Samuel preferres merge with rebase. Samuel will have a git presentation. Possibly next thursday. 

Name discussion
  - "TACO"-But still possible to come with changes until. MicroClassifier.   
  - People like TACO. TACO is the new name preliminairy.

## Meeting 2025-01-22

Time: 10-11+

Attending: Frans, Katarina, Ryan, Sofia, Samuel

### Some questions for Frans primarily

- Is there a confidence score?
  - Each read has been assigned a probability for each taxa.
  - Some issue about identity score in the Emu repo.
- Why not AmpliSeq?
  - AmpliSeq might not have been adapted to long reads at the time.
    - Sofia: Support for PacBio, but still not for Nanopore.
- NF-core template
  - Was used quite a lot in the beginning, but automatic linting was turned off at some point as it seemed to complain about unnecessary things.
- Filtering
  - `longread_qc_qualityfilter_minlength = 1200`
  - `longread_qc_qualityfilter_maxlength = 1800`
  - `longread_qc_qualityfilter_min_mean_q = 94`
  - No trimming of primers (In Örebro those are trimmed in the sequencer).

### Questions for all

- Development resources put into the 16S project:
  - Örebro:
    - Frans: 10-20%
    - Katarina: 50%+ until May
    - Olivia: 20-50%?
    - Mårten: Coordinating
  - Stockholm:
    - 1-1.5 FTE (Sofia + Samuel)
  - Lund:
    - Primarily Ryan. 16S on the backburner (10-20%). Will ramp up closer to the deadline.

- How will the different nodes run in production?
  - Lund: Local infrastructure (dev / production server)
  - Örebro: Local infrastructure. Have had good results with the current version.
  - Stockholm: Implementation in CG Stockholm infrastructure / NF Tower. (Need an update to infrastructure to receive data sequenced outside CG, at the hospital)

- Has there been a proper release?
  - Frans: Not yet. To be decided when and how to release 1.0.
  - Frans: Also please go through the issue list and mark which issues should go for the 1.0 release.

- What are each nodes' plans for ITS and/or 18S?
  - Lund: Will focus on ITS
  - Frans: The plan is to include ITS

### Actions

- [ ] Check through issues and add labels for release 1.0, and please add opinions.
- [ ] Check if we can have the GMS bioinfo meeting before lunch?
- [ ] Create poll for new project name (given that ITS will be included etc)
