# Prompt log

## 2026-09-18

- What I asked: Set up the foundational AI and GitHub files for my public portfolio repository, including AGENTS.md, CLAUDE.md, and the prompt log.
- What you produced: Helped create and refine AGENTS.md and created CLAUDE.md as a pointer to AGENTS.md.
- What was wrong and how it was caught: AGENTS.md and CLAUDE.md were initially being saved by TextEdit as RTF files. This was caught when the filenames appeared as .md.rtf, and the files were converted to plain text before committing.

## 2026-10-11 | ChatGPT (web) | 
- What I asked: Critique my perfect-competition engagement brief. Identify implicit assumptions, unsupported claims, three questions a client might ask, and assess whether the hypothesis is falsifiable. 
- What you produced: The critique identified that the specific allocation of 16 tomato, 18 carrot, and 30 mesclun beds was not strongly justified. It questioned why tomato production should stop at 16 beds, why mesclun should reach its maximum, and why carrots should occupy the remaining beds. It also noted that satisfying bed limits alone does not establish labor feasibility. The hypothesis was judged falsifiable because a different feasible allocation producing higher profit would disprove it. 
- Revisions made: Revised the hypothesis section to clarify the economic reasoning behind the proposed allocation, including revenue per bed, diminishing-returns rates, fertilizer costs, and labor requirements. Kept the allocation as a pre-modeling prediction to be tested rather than a calculated optimum.

## 2026-12-02 | ChatGPT (web) | Help prepare Stage 2 specification, formula-based workbook, README, and audit checklist from the published case and deliverable template. | Produced `capabilities/marginal-analysis/spec.md`, `model.xlsx`, `README.md`, and a desktop audit checklist. Independently enumerated feasible integer mixes using the stated labor and costing rules; the maximum was 10/20/30 with profit about $42,761.66. | Review the generated files, run the required desktop Excel Solver and Farm Profit Lab checks, record actual audit findings, and commit the verified deliverables. |

**2026-12-08 — Gemini:** I asked to pull exact cell coordinates and values from `model.xlsx`, plot marginal cost against price, and help organize my Stage 3 analysis and memo drafts. It returned cell values across `Inputs`, `Model`, `Marginal Cost`, and `Checks`, generated `tomato-mc.png` and `carrot-mesclun-mc.png`, and suggested structural edits and cell citations. I kept the verified cell figures and chart images after checking them against `model.xlsx`, and adjusted file paths.


## Reflection:

AI was useful throughout this project, particularly in developing the initial workbook structure, organizing the marginal cost calculations, generating visualizations, and helping organize the Stage 3 analysis. It also helped identify the optimal production mix and explain the economic reasoning behind the results.

However, AI-generated work required verification. I needed to check that formulas, cell references, and reported values accurately reflected the workbook, particularly when preparing the marginal cost analysis and comparing the model's results against my original Stage 1 hypothesis. I also made sure the final analysis and recommendations were consistent with the model.


Overall, this project demonstrated how AI can assist with building and analyzing an economic model, but also why independently checking formulas, assumptions, and results remains important.


# Prompt Log: Economic Research Paper

**Topic:** U.S. Section 301 Tariffs on Mature-Node Semiconductors  
**Dates:** December 9–10, 2026  

---

## Session Log

### Session 1: Framing & Official Source Identification (December 9, 2026)
* **What I Asked:** Requested assistance identifying primary U.S. government data sources and policy documents covering the U.S. 50% Section 301 tariff on Chinese mature-node (legacy) semiconductors, downstream manufacturing exposure, and domestic semiconductor output/price trends.
* **What Came Back:** Suggested primary datasets and agency reports from the Office of the U.S. Trade Representative (USTR), the U.S. Department of Commerce Bureau of Industry and Security (BIS), and the Federal Reserve Bank of St. Louis.
* **Verification & Action Taken:** Verified every URL and exact statistic directly against the original federal sources:
  * Confirmed the 50% tariff rate effective January 1, 2025, via USTR's September 18, 2024 *Federal Register* Notice of Modification (89 FR 76581) and USTR's November 25, 2026 Section 301 press release.
  * Confirmed the finding that at least two-thirds of surveyed U.S. products contain PRC-fabricated mature-node chips (representing ~2.8% of unit count and ~1.3% of value) and downstream supply-chain visibility percentages (17% full confidence, 17% fairly high confidence) in BIS's December 6, 2024 *Public Report on the Use of Mature-Node Semiconductors*.


### Session 2: Conceptual Model & Figure Specification (December 9–10, 2026)
* **What I Asked:** Asked to generate a conceptual import-tariff supply-and-demand welfare diagram calibrated to the 50% Section 301 tariff rate and short-run domestic supply inelasticity, and clarified whether the diagram plotted raw empirical coordinates or conceptual welfare areas.
* **What Came Back:** Initial web example was a generic textbook tariff diagram; subsequent generation produced a custom conceptual diagram (`figures/tariff-welfare-diagram.png`) labeling $S_{\text{domestic}}$ (steep short-run supply), $D_{\text{U.S.}}$ (downstream U.S. manufacturers), the 50% tariff wedge ($P_t = P_w \times 1.50$), producer surplus gain ($a$), tariff revenue ($c$), and deadweight loss ($b$ and $d$).
* **Verification & Action Taken:** Explicitly framed as a conceptual supply-and-demand welfare model calibrated to verified USTR/BIS/FRED parameters rather than plotted spreadsheet coordinates.

## Reflection

AI was a useful tool in the process of finishing this paper. It was most helpful in helping me conduct research and find reputable sources. It also helped generate a figure based on my specifications which helped visualize and support various points made in the paper. 

I made sure to check and verify any assistance that AI provided. I made sure the generated figure actually matched my specification and intentions. I also reviewed the sources AI provided. I did have to direct AI to make sure to only provide me legitimate, reputable sources. Initially it was providing random company websites as sources for the issues and concepts I wanted to research. However after giving clear guidance AI proceeded to provide more quality sources such as legitimate government sites which proved useful. 

Overall AI was helpful in crafting this paper. It really aided in research. It was an interesting and I feel worthwhile experience having AI help generate my own figure that supports the paper. 
