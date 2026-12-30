---
layout: page
title: Projects
permalink: /projects/
---

Six computational projects, each built to take one specific claim from the
[literature reviews](/publications/) and turn it into something I could measure myself.

None of them is laboratory work and none produced a new scientific finding. The first
two are simplified, illustrative models; the last four are measurements of a known
problem, made on other people's data and software. Each has an English write-up
and an interactive page that runs in the browser with no installation.

## Why glucose is burned to lactate

*Flux balance analysis · [repository](https://github.com/officeofalper/cancer-flux-balance) · [interactive page](https://officeofalper.github.io/cancer-flux-balance/web/)*

A 40-reaction metabolic network of a single cancer cell, solved as a linear program.
The question: why would a cell throw away most of the energy in glucose when its
mitochondria work perfectly well?

Adding one constraint — that enzymes and mitochondria compete for limited room inside
the cell — is enough. Above a threshold of roughly 16, lactate production appears on
its own, without any defect. The model also shows why single-target drugs disappoint:
halving glutaminase activity cuts growth only to 89%, because pyruvate carboxylase
refills the TCA cycle from glucose instead.

## Tumour cells and T cells competing for food

*Differential equations and an agent-based spatial model · [repository](https://github.com/officeofalper/tme-glucose-competition) · [interactive page](https://officeofalper.github.io/tme-glucose-competition/web/)*

Can a tumour disable the immune cells sent to kill it simply by eating first? In the
model there is a sharp threshold: a tumour starting at size 21 is cleared, one starting
at 22 escapes. Past that point a feedback loop closes — less glucose, weaker T cells,
less killing, a bigger tumour.

A drug that blocks glucose uptake reverses this, but only while it stays selective. T
cells run on the same pathway, so once the side effect on them passes roughly 70–80%,
the tumour is no longer cleared within the simulated time. The whole result rests on one assumption, which I state plainly in the
write-up: that tumour cells take up glucose more avidly than T cells do.

## Did the model learn binding, or memorise the benchmark?

*Machine learning on LP-PDBBind · [repository](https://github.com/officeofalper/binding-affinity-leakage) · [interactive page](https://officeofalper.github.io/binding-affinity-leakage/web/)*

Affinity prediction models report high accuracy. How much of it survives a test set
that was built honestly? The same random forest, on the same data, drops from r = 0.67
to 0.54 when only the train/test split changes.

The models here are fingerprint baselines, not the deep networks the review discusses, so
this measures the mechanism rather than their leakage. The sharpest result is a model
shown **only the protein** and never the drug: it cannot
represent binding at all, yet under a random split it scores 0.64. The only thing it
can be doing is recognising the dataset. Leakage does not explain everything, though,
and I say where it stops explaining things.

## When the docking input cannot support a correct answer

*Molecular docking into twelve crystal structures · [repository](https://github.com/officeofalper/sirt-docking) · [interactive page](https://officeofalper.github.io/sirt-docking/web/)*

An inhibitor that opens its own binding pocket in SIRT2, docked into twelve structures of
the same protein. Into the crystal it came from, docking is near-perfect (0.35 Å). Into
the unbound enzyme it is 11 Å wrong and never right — because the correct pose does not
fit there at all: 26 of the ligand's 29 heavy atoms overlap the protein.

So the search did not make a mistake. It was asked to place a molecule in a pocket that
is not open, and it reported the best available alternative with a respectable score and
no warning. Two further structures separate the two possible causes, and the answer is
the pocket rather than the missing ligand. The most troubling case is a structure whose
pocket was opened by a *different* inhibitor: it gives the best score in the whole study
while being 9.7 Å wrong.

## Does a docking rule travel? Testing my own result on a second target

*Eight HSP90 structures, one reference ligand · [repository](https://github.com/officeofalper/hsp90-docking) · [interactive page](https://officeofalper.github.io/hsp90-docking/web/)*

The SIRT2 study above ended with a rule: among a target's co-crystal structures, pick the
one whose bound ligand most resembles your compound. The separation there was perfect. But
I had chosen SIRT2 precisely because its induced fit is extreme, so the rule might only
describe SIRT2. This is the attempt to break it.

The attempt succeeded, in the sense that matters: the rule did not survive. What took three
rounds was finding out why, and each round corrected the one before it.

The first result looked like a confirmation — the same correlation, slightly stronger. Then
I found that my clash count read only protein atoms while the docking ran against protein
plus the waters I had deliberately kept, which had inverted one correlation from +0.80 to
−0.08. Then I ran the control the write-up had itself proposed: give all eight structures
the same water network, and separately remove water altogether. The correlation vanishes in the
transferred-water arm and halves in the waterless one (rho = -0.19 and -0.63), and seven of eight structures dock correctly instead of three. On HSP90,
ligand similarity had been tracking which waters each crystallographer resolved, not the
shape of the pocket.

The same control re-ran the self-docking check that had set the whole protocol, with five
seeds instead of one. The first seed reproduces the 6.29 Å that justified keeping waters;
the other four give 0.92 to 0.95 Å. The decision that shaped the study rested on a single
unlucky run. Both repositories now say so, and the superseded sections are marked rather
than deleted.

## Was the scoring function the weak link?

*MM-GBSA rescoring of the poses above · [repository](https://github.com/officeofalper/mmgbsa-rescoring) · [interactive page](https://officeofalper.github.io/mmgbsa-rescoring/web/)*

The SIRT2 study ended on an uncomfortable number: the best score in it belonged to a wrong
answer. A structure whose pocket had been opened by a different inhibitor scored −12.45
kcal/mol while placing the ligand 9.67 Å out, ahead of the correct structure at −12.19.
Either the docking program's scoring function is too crude, or the problem is deeper than
scoring. MM-GBSA — molecular mechanics plus continuum solvation, one rung below the
expensive free-energy methods — is the cheapest way to tell those apart.

**The answer is yes, and the first version of this study said no.** Rescoring all 35
poses with molecular mechanics and implicit solvent puts the correct receptor first by
9.59 kcal/mol against a seed-to-seed spread of 0.85. The two sets of five values do not
overlap at all, and every one of the five seeds gives the same ordering. The criterion
for calling the inversion repaired was written down before the run, and it is met with
room to spare.

The reason this needs saying twice is that the first version was wrong. The script
selecting poses for rescoring kept the ninth of nine instead of the top one — 10.6 Å from
the crystal rather than 0.36 Å — so every energy in it described a pose the study never
meant to score, and it concluded that the repair was lost in noise. It was not. The error
surfaced when a reader asked whether the scatter came from the minimisation or from the
solvent model; checking meant measuring how far apart those poses actually were, and that
measurement exposed the bug. The withdrawn numbers are kept in the repository rather than
deleted, and the whole account is in the README.

What the corrected run does **not** establish is the general claim. Across seven
structures the correlation between energy and pose accuracy is +0.61 and not significant;
what the energy tracks is how well the pocket holds the ligand, not how close the pose is
to the crystal.

One thing I did not expect: MM-GBSA is about ten times noisier than the docking score it
was meant to improve on.
