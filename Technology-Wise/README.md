# Technology-wise DevOps interview guide

Audited classification of 646 numbered source-derived study groups from 151 reviewed company interview files, plus eight supplementary GitOps practice questions. All original interview files have been reviewed across the initial review and 18 batches; question selection is limited to the seven categories. Selected semantic overlaps and exact duplicate rows have been consolidated; distinct scenarios remain. Questions are paraphrased and consolidated; difficulty levels are editorial estimates. Cross-topic questions may appear in more than one category. Original company-wise files are preserved.

| Technology | Questions |
| --- | ---: |
| [AWS](01-AWS.md) | 159 |
| [Terraform](02-Terraform.md) | 95 |
| [Jenkins](03-Jenkins.md) | 60 |
| [Docker](04-Docker.md) | 45 |
| [Kubernetes](05-Kubernetes.md) | 176 |
| [GitOps and Argo CD](06-GitOps-ArgoCD.md) | 11 |
| [DevSecOps](07-DevSecOps.md) | 100 |
| Total | 646 |

The GitOps file also contains eight separately labeled supplementary questions.

[Return to original repository guide](../README.md)

## Review progress

Batch 1 reviewed: AMEX, Accion Labs, Accolite, Akamai, Alphadyne (two files), Altimetrik, Amadeus Labs. New questions are linked individually to source files. Repeated topics were not added again. Remaining files are pending review; this is not exhaustive.

Batch 2 reviewed: Arrise_Solutions/DevOps_Engineer.md, Aspire/DevOps_Engineer.md, BMW_TechWorks/DevOps_Engineer.md, Belcan/DevOps_Engineer.md, Blue_Yonder/DevOps_Engineer.md, CGI/DevOps_Engineer.md, CMT/SRE.md, CTS/DevOps_Engineer_1.md. Added 40 questions across six categories; merged equivalent questions within the batch and skipped existing equivalents. Questions outside the seven selected technologies are not included. Next unreviewed CTS files: DevOps_Engineer_2.md and DevOps_Engineer_3.md.

Batch 3 reviewed: CTS/DevOps_Engineer_2.md, CTS/DevOps_Engineer_3.md, Capgemini/DevOps_Engineer_1.md, Capgemini/DevOps_Engineer_2.md, Capgemini/DevOps_Engineer_3.md, Cisco/DevOps_Engineer.md, Commonwealth_Bank/SRE_principal.md, Deloitte/DevOps_Engineer_1.md. Added 48 questions; selected duplicate-topic source references appended separately. Commonwealth Bank questions are outside the seven selected categories. Next: Deloitte/DevOps_Engineer_3.md and DevOps_Engineer_4.md (file 2 already reviewed), EPAM/DevOps_Engineer_1.md and DevOps_Engineer_2.md (file 3 already reviewed), then EXL_Service and subsequent unreviewed files. Full deduplication remains pending.

Batch 4 reviewed: Deloitte/DevOps_Engineer_3.md, Deloitte/DevOps_Engineer_4.md, EPAM/DevOps_Engineer_1.md, EPAM/DevOps_Engineer_2.md, EXL_Service/DevOps_Engineer.md, EY/DevOps_Engineer_1.md, EY/DevOps_Engineer_2.md, Elixr_Labs/DevOps_Engineer.md. Added 46 questions across seven categories; selected equivalent questions retained as additional source references rather than new rows. Elixr Labs is primarily Azure-specific and outside the selected categories. Full repository review and comprehensive deduplication remain pending.

Batch 5 reviewed: Emphasis/DevOps_Engineer_1.md, Emphasis/DevOps_Engineer_2.md, Encora/DevOps_Engineer.md, F5/Associate_Consultant.md, Five9/DevOps_Engineer.md, Flentas/DevOps_Engineer.md, HCL/DevOps_Engineer_1.md, HCL/DevOps_Engineer_2.md. Added 46 questions across six categories, with additional references for selected existing questions. GitOps had no distinct new question. Next unreviewed files include HCL/DevOps_Engineer_3.md, HCL/DevOps_Engineer_software.md, Hexaware/DevOps_Engineer.md, IBM/Cloud_Engineer.md and IBM/DevOps_Engineer_1.md through DevOps_Engineer_3.md. Full review and comprehensive deduplication remain pending.

Batch 6 reviewed: HCL/DevOps_Engineer_3.md, HCL/DevOps_Engineer_software.md, Hexaware/DevOps_Engineer.md, IBM/Cloud_Engineer.md, IBM/DevOps_Engineer_1.md, IBM/DevOps_Engineer_2.md, IBM/DevOps_Engineer_3.md, ITC_Infotech/DevOps_Engineer.md. Added 42 questions across six categories; selected duplicate-topic references appended separately. No distinct new GitOps questions. Next batch: identify unreviewed files after ITC_Infotech from the directory tree, skipping all previously reviewed files. Full review and comprehensive deduplication remain pending.

Batch 7 reviewed: Infinite_Solutions/DevOps_Engineer.md, Infosys/DevOps_Engineer_1.md, Infosys/DevOps_Engineer_2.md, Infosys/DevOps_Engineer_3.md, Infosys/SRE.md, Intact_Green_Services/DevOps_Engineer.md, JPMorgan/DevOps_Engineer_1.md, JPMorgan/DevOps_Engineer_senior.md. Added 29 questions across six categories; selected duplicate-topic references appended separately. No distinct new GitOps question. Observability, general SRE, programming and unrelated Azure topics excluded. Next: JPMorgan/DevOps_SRE.md, Koerber_Pharma/DevOps_Engineer.md and subsequent unreviewed files. Full review and comprehensive deduplication remain pending.

Batch 8 reviewed: JPMorgan/DevOps_SRE.md, Koerber_Pharma/DevOps_Engineer.md, LTIMindtree/DevOps_Engineer_1.md, LTIMindtree/DevOps_Engineer_2.md, LTIMindtree/DevOps_Engineer_3.md, LTIMindtree/DevOps_Engineer_4.md, LTIMindtree/DevOps_Engineer_L2.md, L_and_T/DevOps_Engineer.md. Added 39 questions across six categories; GitOps and other categories received additional references for selected existing questions. Next: Marsh_McLennan/DevOps_Engineer.md, Moodys/MLOps_Engineer.md, Morgan_Stanley/Release_Engineer.md, NPCI/DevOps_Engineer.md and subsequent unreviewed files. Full review and comprehensive deduplication remain pending.

Batch 9 reviewed: Marsh_McLennan/DevOps_Engineer.md, Moodys/MLOps_Engineer.md, Morgan_Stanley/Release_Engineer.md, NPCI/DevOps_Engineer.md, NUOS_INFO_Systems/DevOps_Engineer.md, NatWest_Group/DevOps_Engineer.md, Netcracker/DevOps_Engineer.md, Nextturn/DevOps_Engineer.md. Added 34 questions across seven categories; selected equivalent topics retained as additional source references. NatWest questions were mainly Maven and Git, outside the selected categories. Next: Nice/SRE_1.md, Nice/SRE_2.md, Nisum_Technologies/DevOps_Engineer.md, Nitor_Infotech/DevOps_Engineer.md and subsequent unreviewed files. Full review and comprehensive deduplication remain pending.

Batch 10 reviewed: Nice/SRE_1.md, Nice/SRE_2.md, Nisum_Technologies/DevOps_Engineer.md, Nitor_Infotech/DevOps_Engineer.md, OPT_IT/DevOps_Engineer.md, One2N/DevOps_Engineer.md, Optum/DevOps_Engineer.md, Oracle/DevOps_Engineer.md. Added 21 questions across seven categories; selected repeated topics retained as additional source references. Terraform list versus tuple is an editorial interpretation of the ambiguous source wording. Next: Oracle/DevOps_Engineer_2.md, Orion_Innovation/DevOps_Engineer.md, Others/Cloud_Administrator_senior.md, Others/Cloud_Engineer.md and subsequent unreviewed files. Full review and comprehensive deduplication remain pending.

Batch 11 reviewed: Oracle/DevOps_Engineer_2.md, Orion_Innovation/DevOps_Engineer.md, Others/Cloud_Administrator_senior.md, Others/Cloud_Engineer.md, Others/DevOps_Engineer_1.md, Others/DevOps_Engineer_10.md, Others/DevOps_Engineer_11.md, Others/DevOps_Engineer_12.md. Added 26 questions across six categories; selected repeated topics retained as additional source references. No new GitOps question. Ambiguous S3 automatic deletion question clarified as object expiration, not bucket deletion; ambiguous Terraform identity wording generalized to workload identity federation. Next: Others/DevOps_Engineer_13.md onward in tree order. Full review and comprehensive deduplication remain pending.

Batch 12 reviewed: Others/DevOps_Engineer_13.md, Others/DevOps_Engineer_14.md, Others/DevOps_Engineer_15.md, Others/DevOps_Engineer_16.md, Others/DevOps_Engineer_2.md, Others/DevOps_Engineer_3.md, Others/DevOps_Engineer_4.md, Others/DevOps_Engineer_5.md. Added 49 questions across seven categories; selected repeated topics retained as additional source references. Difficulty provisionally marked Intermediate for new rows. General scripting, observability and unrelated pipeline platforms excluded. Next: Others/DevOps_Engineer_6.md onward in tree order. Full review and comprehensive deduplication remain pending.

Batch 13 reviewed: Others/DevOps_Engineer_6.md, Others/DevOps_Engineer_7.md, Others/DevOps_Engineer_8.md, Others/DevOps_Engineer_9.md, Others/DevOps_Engineer_behavioral.md, Others/SRE.md, Perfios/DevOps_Engineer.md, Persistent_Systems/DevOps_Engineer_1.md. Added 17 questions across six categories; selected repeated topics retained as additional source references. General behavioral, scripting, observability and unrelated Azure or GitHub Actions topics excluded. No distinct new GitOps question. Next: Persistent_Systems/DevOps_Engineer_2.md onward in tree order. Full review and comprehensive deduplication remain pending.

Batch 14 reviewed: Persistent_Systems/DevOps_Engineer_2.md, Persistent_Systems/DevOps_Engineer_3.md, Persistent_Systems/DevOps_Engineer_4.md, Plansource_ValueLabs/DevOps_Engineer.md, Publicis_Global_Delivery/DevOps_Engineer.md, Qburst/DevOps_Engineer.md, Qentelli_Solutions/DevOps_Engineer.md, Rapidsoft/DevOps_Engineer.md. Added 26 questions across six categories; selected repeated topics retained as additional source references. Source wording PDP interpreted provisionally as PDB. General Azure, GCP, scripting and unrelated CI platform topics excluded; cross-cloud questions relevant to selected technologies retained. No distinct new GitOps question. Next: RelevantZ/DevOps_Engineer.md onward in tree order, skipping previously reviewed files. Full review and comprehensive deduplication remain pending.

Batch 15 reviewed: RelevantZ/DevOps_Engineer.md, SAP/DevOps_Engineer.md, Sapient/DevOps_Engineer.md, Sigmoid/DevOps_Engineer_1.md, Sigmoid/DevOps_Engineer_2.md, Sigmoid/DevOps_Engineer_3.md, Sonata_Software/DevOps_Engineer_1.md, Sonata_Software/DevOps_Engineer_2.md. Skipped Sigmoid/DevOps_Engineer_4.md (initial review). Added 33 questions across six categories; selected repeated topics retained as additional source references. General scripting, unrelated Azure and GitLab topics excluded. No distinct Jenkins question. Next: Sony/DevOps_Engineer.md onward, skipping SquareOps and other previously reviewed files. Full review and comprehensive deduplication remain pending.

Batch 16 reviewed: Sony/DevOps_Engineer.md, Syncortex/Release_Engineer.md, Synechron/DevOps_Engineer_1.md, Synechron/DevOps_Engineer_2.md, Synechron/DevOps_Engineer_3.md, TCS/DevOps_Engineer_1.md, TCS/DevOps_Engineer_2.md, TCS/SRE_1.md. Skipped SquareOps (initial review). Added 29 questions across seven categories; selected repeated topics retained as additional source references. General Ansible, scripting, Git, SRE and unrelated Azure topics excluded. CPU-triggered EC2 question interpreted as autoscaling with S3 retrieval. Next: TCS/SRE_2.md onward, skipping Virtusa (initial review). Full review and comprehensive deduplication remain pending.

Batch 17 reviewed: TCS/SRE_2.md, Techdome/DevOps_Engineer.md, Turning/Cloud_Engineer.md, UST/Cloud_Platform_Engineer.md, Verizon/DevOps_Engineer.md, Volkswagen_Group_Digital/DevOps_Engineer.md, Wikreate_Media/DevOps_Engineer.md, Wipro/DevOps_Engineer_1.md. Skipped Virtusa (initial review). Added 22 questions across five categories; selected repeated topics retained as additional source references. General Linux, Git, scripting, incident communication and unrelated Azure topics excluded. No distinct new Jenkins or GitOps questions. Next: Wipro/DevOps_Engineer_2.md onward (seven remaining files in tree order). Full review and comprehensive deduplication remain pending.

Batch 18 reviewed: Wipro/DevOps_Engineer_2.md, Wipro/DevOps_Engineer_3.md, Wipro/DevOps_Engineer_4.md, Wipro/DevOps_Engineer_5.md, ZS_Associates/DevOps_Engineer.md, Zensar/DevOps_Engineer.md, ZopSmart/DevOps_Engineer.md. Added 27 questions across seven categories. Selected repeated topics retained as additional references. General Ansible, scripting, Git and unrelated Azure topics excluded. HTTP-to-HTTPS question clarified to distinguish redirect from TLS termination.

## Coverage verification

Initial review: Amazon/DevOps_Consultant_1.md, Amazon/DevOps_Consultant_2.md, Accenture/DevOps_Engineer.md, Deloitte/DevOps_Engineer_2.md, EPAM/DevOps_Engineer_3.md, SquareOps/DevOps_Engineer.md, Sigmoid/DevOps_Engineer_4.md, Virtusa/Tech_Lead.md.

Batch 1 exact paths: AMEX/DevOps_Engineer.md, Accion_Labs/SRE.md, Accolite/DevOps_Engineer.md, Akamai/SRE.md, Alphadyne/DevOps_Engineer_1.md, Alphadyne/DevOps_Engineer_2.md, Altimetrik/SRE.md, Amadeus_Labs/SRE.md.

Directory tree: 151 original interview Markdown files (root README excluded). Review log matched 151 paths. Missing: none. Comprehensive semantic deduplication and source-link audit remain pending. Original files preserved.

## Final quality audit

All seven files reorganized by subtopic and numbered continuously within each technology. 677 source-derived rows before audit; 646 study groups after consolidation; eight supplementary GitOps prompts retained separately. Total study entries: 654. Merged groups can contain multiple related prompts; counts refer to rows, not individual interrogative sentences. Difficulty standardized to Basic, Intermediate and Advanced (former Practical mapped to Intermediate). All 996 relative source-link occurrences checked against original main tree; invalid targets: 0. This validates paths, not individual attribution accuracy. Initial category-level references and additional topic-level references remain separately labeled. Frequently referenced groups use distinct company folders explicitly linked to a row, not comprehensive interview frequency. Selected semantic merges completed; residual overlap across technologies and supplementary prompts may remain. Original company files unchanged; no merge into main.

## Additional DevOps topics

[Additional DevOps interview questions](08-Additional-DevOps-Topics.md): 385 extracted study entries plus an index of all 151 original interview files. Further extraction pending. These entries are separate from the 654 audited study entries in the original seven categories.

Additional extraction batch 1: 8/151 files reviewed in this pass; 48 entries added, 79 total additional entries (including 31 seed entries). Reviewed: AMEX/DevOps_Engineer.md, Accenture/DevOps_Engineer.md, Accion_Labs/SRE.md, Accolite/DevOps_Engineer.md, Akamai/SRE.md, Alphadyne/DevOps_Engineer_1.md, Alphadyne/DevOps_Engineer_2.md, Altimetrik/SRE.md. Next: Amadeus_Labs/SRE.md onward.

Additional extraction batch 2: 16/151 files reviewed in this pass; 23 entries added, 102 total additional entries. Six existing rows received source references. Reviewed: Amadeus_Labs/SRE.md, Amazon/DevOps_Consultant_1.md, Amazon/DevOps_Consultant_2.md, Arrise_Solutions/DevOps_Engineer.md, Aspire/DevOps_Engineer.md, BMW_TechWorks/DevOps_Engineer.md, Belcan/DevOps_Engineer.md, Blue_Yonder/DevOps_Engineer.md. Next: CGI/DevOps_Engineer.md onward.

Additional extraction batch 3: 24/151 files reviewed in this pass; 32 entries added, 134 total additional entries. Ten existing rows received source references. Reviewed: CGI/DevOps_Engineer.md, CMT/SRE.md, CTS/DevOps_Engineer_1.md, CTS/DevOps_Engineer_2.md, CTS/DevOps_Engineer_3.md, Capgemini/DevOps_Engineer_1.md, Capgemini/DevOps_Engineer_2.md, Capgemini/DevOps_Engineer_3.md. Next: Cisco/DevOps_Engineer.md onward.

Additional extraction batch 4: 32/151 files reviewed in this pass; 28 entries added, 162 total additional entries. 9 existing rows received source references. Reviewed: Cisco/DevOps_Engineer.md, Commonwealth_Bank/SRE_principal.md, Deloitte/DevOps_Engineer_1.md, Deloitte/DevOps_Engineer_2.md, Deloitte/DevOps_Engineer_3.md, Deloitte/DevOps_Engineer_4.md, EPAM/DevOps_Engineer_1.md, EPAM/DevOps_Engineer_2.md. Next: EPAM/DevOps_Engineer_3.md onward.

Additional extraction batch 5: 40/151 files reviewed in this pass; 41 entries added, 203 total additional entries. 11 existing rows received source references. Reviewed: EPAM/DevOps_Engineer_3.md, EXL_Service/DevOps_Engineer.md, EY/DevOps_Engineer_1.md, EY/DevOps_Engineer_2.md, Elixr_Labs/DevOps_Engineer.md, Emphasis/DevOps_Engineer_1.md, Emphasis/DevOps_Engineer_2.md, Encora/DevOps_Engineer.md. Next: F5/Associate_Consultant.md onward.

Additional extraction batch 6: 48/151 files reviewed in this pass; 23 entries added, 226 total additional entries. 9 existing rows received source references. Reviewed: F5/Associate_Consultant.md, Five9/DevOps_Engineer.md, Flentas/DevOps_Engineer.md, HCL/DevOps_Engineer_1.md, HCL/DevOps_Engineer_2.md, HCL/DevOps_Engineer_3.md, HCL/DevOps_Engineer_software.md, Hexaware/DevOps_Engineer.md. Next: IBM/Cloud_Engineer.md onward.

Additional extraction batch 7: 56/151 files reviewed in this pass; 31 entries added, 257 total additional entries. 18 existing rows received source references or variants. Reviewed: IBM/Cloud_Engineer.md, IBM/DevOps_Engineer_1.md, IBM/DevOps_Engineer_2.md, IBM/DevOps_Engineer_3.md, ITC_Infotech/DevOps_Engineer.md, Infinite_Solutions/DevOps_Engineer.md, Infosys/DevOps_Engineer_1.md, Infosys/DevOps_Engineer_2.md. Next: Infosys/DevOps_Engineer_3.md onward.

Additional extraction batch 8: 64/151 files reviewed in this pass; 49 entries added, 306 total additional entries. 16 existing rows received source references. Reviewed: Infosys/DevOps_Engineer_3.md, Infosys/SRE.md, Intact_Green_Services/DevOps_Engineer.md, JPMorgan/DevOps_Engineer_1.md, JPMorgan/DevOps_Engineer_senior.md, JPMorgan/DevOps_SRE.md, Koerber_Pharma/DevOps_Engineer.md, LTIMindtree/DevOps_Engineer_1.md. Next: LTIMindtree/DevOps_Engineer_2.md onward.

Additional extraction batch 9: 72/151 files reviewed in this pass; 34 entries added, 340 total additional entries. 15 existing rows received source references or variants. Reviewed: LTIMindtree/DevOps_Engineer_2.md, LTIMindtree/DevOps_Engineer_3.md, LTIMindtree/DevOps_Engineer_4.md, LTIMindtree/DevOps_Engineer_L2.md, L_and_T/DevOps_Engineer.md, Marsh_McLennan/DevOps_Engineer.md, Moodys/MLOps_Engineer.md, Morgan_Stanley/Release_Engineer.md. Next: NPCI/DevOps_Engineer.md onward.

Additional extraction batch 10: 80/151 files reviewed in this pass; 30 entries added, 370 total additional entries. 16 existing rows received source references or variants. Reviewed: NPCI/DevOps_Engineer.md, NUOS_INFO_Systems/DevOps_Engineer.md, NatWest_Group/DevOps_Engineer.md, Netcracker/DevOps_Engineer.md, Nextturn/DevOps_Engineer.md, Nice/SRE_1.md, Nice/SRE_2.md, Nisum_Technologies/DevOps_Engineer.md. Next: Nitor_Infotech/DevOps_Engineer.md onward.

Additional extraction batch 11: 88/151 files reviewed in this pass; 15 entries added, 385 total additional entries. 11 existing rows received source references or variants. Reviewed: Nitor_Infotech/DevOps_Engineer.md, OPT_IT/DevOps_Engineer.md, One2N/DevOps_Engineer.md, Optum/DevOps_Engineer.md, Oracle/DevOps_Engineer.md, Oracle/DevOps_Engineer_2.md, Orion_Innovation/DevOps_Engineer.md, Others/Cloud_Administrator_senior.md. Next: Others/Cloud_Engineer.md onward.

Additional extraction batch 12: 96/151 files reviewed in this pass; 51 entries added, 436 total additional entries. 20 existing rows received source references. Reviewed: Others/Cloud_Engineer.md, Others/DevOps_Engineer_1.md, Others/DevOps_Engineer_10.md, Others/DevOps_Engineer_11.md, Others/DevOps_Engineer_12.md, Others/DevOps_Engineer_13.md, Others/DevOps_Engineer_14.md, Others/DevOps_Engineer_15.md. Next: Others/DevOps_Engineer_16.md onward.

Additional extraction batch 13: 104/151 files reviewed in this pass; 37 entries added, 473 total additional entries. 15 existing rows received source references or variants. Reviewed: Others/DevOps_Engineer_16.md, Others/DevOps_Engineer_2.md, Others/DevOps_Engineer_3.md, Others/DevOps_Engineer_4.md, Others/DevOps_Engineer_5.md, Others/DevOps_Engineer_6.md, Others/DevOps_Engineer_7.md, Others/DevOps_Engineer_8.md. Next: Others/DevOps_Engineer_9.md onward.

Additional extraction batch 14: 112/151 files reviewed in this pass; 38 entries added, 511 total additional entries. 14 existing rows received source references or variants. Reviewed: Others/DevOps_Engineer_9.md, Others/DevOps_Engineer_behavioral.md, Others/SRE.md, Perfios/DevOps_Engineer.md, Persistent_Systems/DevOps_Engineer_1.md, Persistent_Systems/DevOps_Engineer_2.md, Persistent_Systems/DevOps_Engineer_3.md, Persistent_Systems/DevOps_Engineer_4.md. Next: Plansource_ValueLabs/DevOps_Engineer.md onward.

Additional extraction batch 15: 120/151 files reviewed in this pass; 29 entries added, 540 total additional entries. 12 existing rows received source references or variants. Reviewed: Plansource_ValueLabs/DevOps_Engineer.md, Publicis_Global_Delivery/DevOps_Engineer.md, Qburst/DevOps_Engineer.md, Qentelli_Solutions/DevOps_Engineer.md, Rapidsoft/DevOps_Engineer.md, RelevantZ/DevOps_Engineer.md, SAP/DevOps_Engineer.md, Sapient/DevOps_Engineer.md. Next: Sigmoid/DevOps_Engineer_1.md onward.

Additional extraction batch 16: 128/151 files reviewed in this pass; 41 entries added, 581 total additional entries. 16 existing rows received source references or variants. Reviewed: Sigmoid/DevOps_Engineer_1.md, Sigmoid/DevOps_Engineer_2.md, Sigmoid/DevOps_Engineer_3.md, Sigmoid/DevOps_Engineer_4.md, Sonata_Software/DevOps_Engineer_1.md, Sonata_Software/DevOps_Engineer_2.md, Sony/DevOps_Engineer.md, SquareOps/DevOps_Engineer.md. Next: Syncortex/Release_Engineer.md onward.

Additional extraction batch 17: 136/151 files reviewed in this pass; 32 entries added, 613 total additional entries. 28 existing rows received source references or variants. Reviewed: Syncortex/Release_Engineer.md, Synechron/DevOps_Engineer_1.md, Synechron/DevOps_Engineer_2.md, Synechron/DevOps_Engineer_3.md, TCS/DevOps_Engineer_1.md, TCS/DevOps_Engineer_2.md, TCS/SRE_1.md, TCS/SRE_2.md. Next: Techdome/DevOps_Engineer.md onward.

Additional extraction batch 18: 144/151 files reviewed in this pass; 25 entries added, 638 total additional entries. 20 existing rows received source references or variants. Reviewed: Techdome/DevOps_Engineer.md, Turning/Cloud_Engineer.md, UST/Cloud_Platform_Engineer.md, Verizon/DevOps_Engineer.md, Virtusa/Tech_Lead.md, Volkswagen_Group_Digital/DevOps_Engineer.md, Wikreate_Media/DevOps_Engineer.md, Wipro/DevOps_Engineer_1.md. Next: Wipro/DevOps_Engineer_2.md onward (final seven files).

Additional extraction batch 19: 151/151 files reviewed in this pass; 18 entries added, 656 total additional entries. 9 existing rows received source references or variants. Reviewed: Wipro/DevOps_Engineer_2.md, Wipro/DevOps_Engineer_3.md, Wipro/DevOps_Engineer_4.md, Wipro/DevOps_Engineer_5.md, ZS_Associates/DevOps_Engineer.md, Zensar/DevOps_Engineer.md, ZopSmart/DevOps_Engineer.md.


## Current totals — structural audit

| Category | Numbered study entries |
| --- | ---: |
| 01-AWS | 159 |
| 02-Terraform | 95 |
| 03-Jenkins | 60 |
| 04-Docker | 45 |
| 05-Kubernetes | 176 |
| 06-GitOps-ArgoCD | 11 |
| 07-DevSecOps | 100 |
| 08-Additional-DevOps-Topics | 643 |
| Supplementary GitOps prompts | 8 |
| Total | 1297 |

- 11 normalized wording duplicates and two selected semantic overlaps consolidated; references retained.
- Additional topics regrouped by subject; difficulty labels heuristic.
- Historical review log matches 151/151 original paths. 2133 relative source-link occurrences checked; 0 invalid.
- 82 numbered rows lack individual source links. Existing candidate references and frequency counts are not independently verified against source question text.
- This structural audit does not constitute a fresh review of all 151 source contents. Missing-question detection, exhaustive semantic deduplication, and individual source attribution verification remain pending. Historical counts below or above are snapshots, not current totals.

## Current totals — source-content audit batch 1

[Question-level coverage record](Source-Coverage-Audit.md)

| Category | Numbered entries |
| --- | ---: |
| 01-AWS | 160 |
| 02-Terraform | 98 |
| 03-Jenkins | 60 |
| 04-Docker | 45 |
| 05-Kubernetes | 180 |
| 06-GitOps-ArgoCD | 11 |
| 07-DevSecOps | 101 |
| 08-Additional-DevOps-Topics | 643 |
| Supplementary GitOps | 8 |
| Total | 1306 |

Fresh source review: 8/151 files; 102 grouped prompt mappings; 9 additions; 16 new references on existing rows. 67 numbered rows still lack individual links. Existing unmatched references were retained, not certified or corrected. New entries may overlap existing semantic variants; further consolidation and mapping precision checks pending. Historical frequency summaries have not been refreshed. Next batch: Amadeus_Labs through Blue_Yonder.

## Current totals — source-content audit batch 2

| Category | Numbered entries |
| --- | ---: |
| 01-AWS | 165 |
| 02-Terraform | 99 |
| 03-Jenkins | 60 |
| 04-Docker | 45 |
| 05-Kubernetes | 183 |
| 06-GitOps-ArgoCD | 11 |
| 07-DevSecOps | 101 |
| 08-Additional-DevOps-Topics | 643 |
| Supplementary GitOps | 8 |
| Total | 1315 |

Fresh review: 16/151 files; 218 cumulative grouped prompt mappings. Batch 2: 116 mappings, 9 additions, 28 additional existing-row references. 54 rows lack individual source links. Unmatched historical attributions retained; exhaustive semantic deduplication, frequency refresh and mapping precision checks pending. Next: CGI through Capgemini DevOps Engineer 3.

## Current totals — source-content audit batch 2

| Category | Numbered entries |
| --- | ---: |
| 01-AWS | 165 |
| 02-Terraform | 99 |
| 03-Jenkins | 60 |
| 04-Docker | 45 |
| 05-Kubernetes | 183 |
| 06-GitOps-ArgoCD | 11 |
| 07-DevSecOps | 101 |
| 08-Additional-DevOps-Topics | 643 |
| Supplementary GitOps | 8 |
| Total | 1315 |

Fresh source review: 16/151 files; batch 2 coverage record contains 116 grouped mappings. Nine additional numbered entries compared with batch 1. 54 numbered rows lack individual source links. Historical unmatched attributions retained; exhaustive semantic deduplication and attribution verification pending. Next: CGI through Capgemini DevOps Engineer 3.

## Current totals — source-content audit batch 3

| Category | Numbered entries |
| --- | ---: |
| 01-AWS | 170 |
| 02-Terraform | 99 |
| 03-Jenkins | 60 |
| 04-Docker | 45 |
| 05-Kubernetes | 183 |
| 06-GitOps-ArgoCD | 11 |
| 07-DevSecOps | 101 |
| 08-Additional-DevOps-Topics | 643 |
| Supplementary GitOps | 8 |
| Total | 1320 |

Fresh source review: 24/151 files; batch 3 has 130 grouped mappings, five new entries and 23 additional references. 50 numbered rows lack individual links. Historical unmatched references retained; exhaustive semantic deduplication and attribution verification pending. Next: Cisco through EPAM DevOps Engineer 2.

## Current totals — source-content audit batch 4

| Category | Numbered entries |
| --- | ---: |
| 01-AWS | 175 |
| 02-Terraform | 100 |
| 03-Jenkins | 60 |
| 04-Docker | 45 |
| 05-Kubernetes | 184 |
| 06-GitOps-ArgoCD | 11 |
| 07-DevSecOps | 101 |
| 08-Additional-DevOps-Topics | 643 |
| Supplementary GitOps | 8 |
| Total | 1327 |

Fresh source review: 32/151 files; batch 4 has 175 grouped mappings, seven new entries and 61 additional references. 34 numbered rows lack individual links. Historical unmatched references retained; exhaustive semantic deduplication and attribution verification pending. Next: EPAM DevOps Engineer 3 through Encora.

## Current totals — source-content audit batch 5

| Category | Numbered entries |
| --- | ---: |
| 01-AWS | 175 |
| 02-Terraform | 103 |
| 03-Jenkins | 60 |
| 04-Docker | 46 |
| 05-Kubernetes | 187 |
| 06-GitOps-ArgoCD | 11 |
| 07-DevSecOps | 101 |
| 08-Additional-DevOps-Topics | 643 |
| Supplementary GitOps | 8 |
| Total | 1334 |

Fresh source review: 40/151 files; batch 5 has 161 grouped mappings, seven new entries and 48 additional references. 22 numbered rows lack individual links. EY 2 Grafana-Prometheus attribution absent on checked row; no removal required. Historical unmatched references retained; exhaustive semantic deduplication and attribution verification pending. Next: F5 through Hexaware.

## Current totals — source-content audit batch 6

| Category | Numbered entries |
| --- | ---: |
| 01-AWS | 178 |
| 02-Terraform | 106 |
| 03-Jenkins | 60 |
| 04-Docker | 46 |
| 05-Kubernetes | 188 |
| 06-GitOps-ArgoCD | 12 |
| 07-DevSecOps | 106 |
| 08-Additional-DevOps-Topics | 643 |
| Supplementary GitOps | 8 |
| Total | 1347 |

Fresh source review: 48/151 files; batch 6 has 137 grouped mappings, 13 new entries and 38 additional references. 21 numbered rows lack individual links. Historical unmatched references retained; exhaustive semantic deduplication and attribution verification pending. Next: IBM Cloud Engineer through Infosys DevOps Engineer 2.

## Current totals — source-content audit batch 7

| Category | Numbered entries |
| --- | ---: |
| 01-AWS | 179 |
| 02-Terraform | 108 |
| 03-Jenkins | 61 |
| 04-Docker | 46 |
| 05-Kubernetes | 191 |
| 06-GitOps-ArgoCD | 12 |
| 07-DevSecOps | 106 |
| 08-Additional-DevOps-Topics | 643 |
| Supplementary GitOps | 8 |
| Total | 1354 |

Fresh source review: 56/151 files; batch 7 has 124 grouped mappings, seven new entries and 23 additional references. 20 numbered rows lack individual links. Historical unmatched references retained; exhaustive semantic deduplication and attribution verification pending. Next: Infosys/DevOps_Engineer_3.md, Infosys/SRE.md, Intact_Green_Services/DevOps_Engineer.md, JPMorgan/DevOps_Engineer_1.md, JPMorgan/DevOps_Engineer_senior.md, JPMorgan/DevOps_SRE.md, Koerber_Pharma/DevOps_Engineer.md, LTIMindtree/DevOps_Engineer_1.md.
