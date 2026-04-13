# Introduction Reorganization Plan

## Guiding Principle

The global intro should set the stage for the *entire thesis* — the big questions, the broad context, and the two lines of work. The individual paper intros should then focus on the *specific* setup, questions, and results of each paper, without re-explaining the global context.

---

## 1. New Global Introduction

### Structure and Sentiments

**Opening paragraph (keep as-is, minor polish):**
't Hooft's 1974 discovery, the open question of whether *any* large-N matrix theory defines a string theory, the paradigmatic AdS/CFT example, and the definition of Twisted Holography as the B-model holographic setup. This is currently the first paragraph of the global intro and sets the right tone. One small fix: "This is holographic duality goes by the name" -> grammatical correction.

**New paragraph — What is Twisted Holography (moved from Paper 1 intro):**
The Costello-Gaiotto construction: stack of N D-branes on C inside C^3, worldvolume chiral algebra, bulk Kodaira-Spencer/BCOV theory, geometry transitioning from C^3 to SL_2(C). This is currently the second paragraph of the Paper 1 intro (lines 19 of Intros.tex). It is *general context about Twisted Holography*, not specific to the D-brane paper's results, so it belongs in the global intro.

**New paragraph — The 't Hooft expansion and the open problem (moved from Paper 2 intro):**
The 't Hooft expansion as genus expansion, its role in holography, the problem of non-geometric backgrounds at weak coupling, and the question of whether any QFT with a 't Hooft expansion admits a string dual. This draws from the first ~4 paragraphs of the Paper 2 intro (lines 54-63 of Intros.tex), condensed. These paragraphs set up the *grand question* that motivates the whole thesis, not just Paper 2.

**Two contributions paragraph (keep, slightly expand):**
The current bullet points listing the two efforts. Expand each bullet by one sentence to give a bit more flavor:
- First bullet: mention the D1-D5 brane systems, derived coherent sheaves, and SO/Sp extensions.
- Second bullet: mention the categorical/'t Hooft completeness perspective and nc Calabi-Yau geometries.

**Closing paragraph (keep as-is):**
The sentence about the second effort having the additional underlying goal of a general framework.

### What is NOT moved to global intro:
- The specific D1/D5 dictionary, fermionic determinant rewriting, instanton deformations — these are Paper 1 specifics.
- The dg-TQFT/TFT formalism, categorical constructions, specific nc CY fibration equation — these are Paper 2 specifics.
- The 't Hooft completeness conjecture formulation — this is a key result/proposal of Paper 2.

---

## 2. New Paper 1 Introduction

### Structure and Sentiments

**Opening (shortened):**
Remove the first two paragraphs that explain what Twisted Holography is (moved to global intro). Start instead with a brief sentence orienting the reader: "In the context of Twisted Holography (reviewed in the Introduction above)..." or simply begin directly with the existing D1/D5 setup.

**The D1/D5 dictionary and driving question (keep as-is):**
Lines 21-32 of Intros.tex. The D1 branes from determinant operators (cite giant_gravitons_kasia), the D5 branes from quarks I(z), J(z) (cite costello2021twistedholography), the dictionary display, and the driving question about instantonic deformations. This is specific to Paper 1.

**The answer — fermionic rewriting and deformation (keep as-is):**
Lines 34-43. The det(O) = integral over fermions, the I*psi + psibar*J deformation, the derived coherent sheaf construction. Paper 1 specific.

**SO/Sp extension (keep as-is):**
Lines 44-47. The extension to Sp(2N) antisymmetric, SO/Sp cases, Z_2 identifications. Paper 1 specific.

**Structure of the paper subsection (keep as-is):**
Lines 49-51.

### Summary of changes to Paper 1 intro:
- Remove paragraphs 1-2 (general Twisted Holography review) — now in global intro.
- The rest stays.

---

## 3. New Paper 2 Introduction

### Structure and Sentiments

**Opening (shortened):**
Remove the first ~4 paragraphs that set up the general 't Hooft expansion context and the open question of non-geometric backgrounds (lines 54-63). These are now in the global intro. Begin instead with a brief transitional sentence and then go into the 't Hooft completeness conjecture, which is a *specific proposal* of this paper.

**'t Hooft completeness conjecture (keep):**
Lines 63-66. The conjecture formulation and the challenge it poses. This is a key contribution of Paper 2.

**dg-TQFT / TFT formalism (keep as-is):**
Lines 68-78. The conformal gauge critique, dg-TQFT definition, TFT algebraic/categorical definitions, Turaev-Viro example, D-brane categories. This is the specific technical framework of Paper 2.

**The strategy and nc CY geometries (keep as-is):**
Lines 78-93. The strategy of building D-brane categories from QFT, nc CY construction, the fibration equation, geometric transition, the claim, the figure. Paper 2 specific.

**Cautionary note on IR divergences (keep as-is):**
Line 80. Specific technical caveat of Paper 2.

**Testing 't Hooft completeness (keep as-is):**
Lines 82-84. The specific testing ground (2d chiral gauge theories from N=2 SCFTs).

### Summary of changes to Paper 2 intro:
- Remove paragraphs 1-4 (general 't Hooft expansion, role in holography, non-geometric backgrounds, the open question) — now condensed in global intro.
- Keep from "'t Hooft completeness" conjecture onward.

---

## 4. Movement Tracking

| Content | Originally in | Moves to | Notes |
|---------|--------------|----------|-------|
| What is Twisted Holography — Costello-Gaiotto construction, D-branes on C in C^3, chiral algebra on worldvolume, KS/BCOV in bulk, C^3 -> SL_2(C) | Paper 1 intro, paragraphs 1-2 (Intros.tex lines 17-19) | Global intro, new paragraph 2 | General context, not Paper 1 specific |
| 't Hooft expansion basics — genus expansion analogy, D-branes and open strings | Paper 2 intro, paragraph 1 (Intros.tex lines 54-55) | Global intro, new paragraph 3 (condensed) | General context for the whole thesis |
| Role in holography — large lambda gives weakly-curved strings, small lambda is non-geometric | Paper 2 intro, paragraph 2 (Intros.tex lines 57-59) | Global intro, new paragraph 3 (condensed) | Motivates the grand question |
| The open question — does any QFT with 't Hooft expansion have a string dual? | Paper 2 intro, paragraph 3-4 (Intros.tex lines 61-63) | Global intro, new paragraph 3 (condensed) | The central motivating question of the thesis |
| References to Costello-Gaiotto 2018 and literature context for TH | Paper 1 intro, paragraph 1 (Intros.tex line 17) | Global intro, absorbed into paragraph 2 | Literature context |

| Content | Stays in | Notes |
|---------|----------|-------|
| D1/D5 dictionary, driving question, fermionic det rewriting, deformation, derived sheaf construction | Paper 1 intro | Specific results of Paper 1 |
| SO/Sp extension, Z_2 identifications | Paper 1 intro | Specific results of Paper 1 |
| Structure of the paper (Paper 1) | Paper 1 intro | Paper 1 specific |
| 't Hooft completeness conjecture | Paper 2 intro | Key proposal of Paper 2 |
| dg-TQFT/TFT formalism, categorical definitions | Paper 2 intro | Technical framework of Paper 2 |
| nc CY geometry construction, fibration, geometric transition | Paper 2 intro | Specific results of Paper 2 |
| IR divergences caveat | Paper 2 intro | Technical caveat of Paper 2 |
| Testing in 2d chiral gauge theories | Paper 2 intro | Specific scope of Paper 2 |
