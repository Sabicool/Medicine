---
anki-deck: "CICM Primary::D Cardiovascular System::D7 Cardiovascular Pharmacology"
date: 2026-12-28
Rotations:
  - "[[Intensive Care Unit]]"
  - "[[Emergency Medicine]]"
  - "[[02 Rotations/Cardiology|Cardiology]]"
tags:
  - notes
aliases:
  - Vasopressors
  - Ionotropes
---

- See also:
	- [[Shock]]
# Overview
- Usual doses are in each drug's callout

| Drug          | Acts on                                      | Onset | Duration                 | Elimination | Key feature                                          |
| ------------- | -------------------------------------------- | ----- | ------------------------ | ----------- | ---------------------------------------------------- |
| Noradrenaline | $\alpha_1$, some $\beta_1$                   | [gap] | 30–40 min                | MAO & COMT  | First line in most shock                             |
| Metaraminol   | $\alpha_1$, releases noradrenaline           | [gap] | 20–60 min                | [gap]       | Can be given peripherally as a bridge                |
| Ephedrine     | $\alpha$ and $\beta$, releases noradrenaline | [gap] | [gap]                    | Resists MAO | ↑ HR as well as ↑ BP                                 |
| Adrenaline    | $\beta$ at low doses, $\alpha$ at high doses | [gap] | [gap]                    | MAO         | Anaphylaxis and cardiac arrest                       |
| Vasopressin   | $V_1$, $V_2$                                 | [gap] | Half-life 17–35 min      | [gap]       | Noradrenaline-sparing, fixed rate                    |
| Terlipressin  | $V_1$                                        | [gap] | [gap]                    | [gap]       | Hepatorenal syndrome and variceal bleeding           |
| Dobutamine    | $\beta_1$, $\beta_2$                         | [gap] | [gap]                    | [gap]       | Inotrope that ↓ SVR                                  |
| Milrinone     | PDE3                                         | [gap] | Longer than dobutamine   | Renal       | Inotrope that ↓ PVR, works without $\beta$ receptors |
| Phenylephrine | $\alpha_1$ only                              | [gap] | Shorter than metaraminol | [gap]       | ↑ SVR with no inotropy                               |

## Classes
- **Vasopressors** raise SVR and **inotropes** raise contractility, and several drugs do both ([[#^fig-inotrope-vasopressor-classes|Figure]])

![[inotrope-vasopressor-classes.svg|Vasoactive drugs by their effect on contractility and vascular tone]] ^fig-inotrope-vasopressor-classes

## Mechanisms
- $\alpha_1$ and $V_1$ receptors are both $G_q$-coupled, so they raise intracellular $\ce{Ca^2+}$ and constrict vascular smooth muscle ([[#^fig-vasoactive-signalling|Figure]])
- $\beta_1$ and $\beta_2$ are both $G_s$-coupled and raise cAMP. In the heart that means more $\ce{Ca^2+}$ entry and more contractility, but in vascular smooth muscle it means relaxation
- Milrinone raises cAMP without a receptor, by blocking its breakdown by PDE3. Hence it still works when $\beta$ receptors are downregulated, and it dilates as well

![[vasoactive-signalling.svg|How the vasoactive drugs signal in vascular smooth muscle and the cardiomyocyte. Membrane and receptors adapted from Servier Medical Art, CC BY 4.0]] ^fig-vasoactive-signalling

> [!card]- Why does a rise in cAMP increase contractility in the heart but relax vascular smooth muscle?
> In the cardiomyocyte PKA increases $\ce{Ca^2+}$ entry. In vascular smooth muscle it reduces myosin light chain kinase activity, so the muscle relaxes.
> ![[vasoactive-signalling.svg|How the vasoactive drugs signal]]
> %% anki: 1798460781230 %%

> [!card]- Why does milrinone still work when β receptors are downregulated?
> It blocks PDE3, which breaks down cAMP, so it doesn't need the receptor.
> ![[vasoactive-signalling.svg|How the vasoactive drugs signal]]
> %% anki: 1798460782135 %%

## Direct and Indirect Sympathomimetics

![[sympathomimetic-mechanisms.svg|Direct and indirect sympathomimetics: phenylephrine acts on α1 alone, metaraminol and ephedrine also release stored noradrenaline]] ^fig-sympathomimetic-mechanisms

> [!card]- How do phenylephrine, metaraminol and ephedrine differ in mechanism?
> - Phenylephrine: direct α1 only
> - Metaraminol: direct α1 plus noradrenaline release
> - Ephedrine: direct α and β plus noradrenaline release
> ![[sympathomimetic-mechanisms.svg|Direct and indirect sympathomimetics]]
> %% anki: 1798460783098 %%

### With MAO Inhibitors
- MAO breaks down noradrenaline in the nerve terminal (see [[Enzymes]]), so blocking it lets noradrenaline build up ([[#^fig-maoi-sympathomimetics|Figure]])
- **Indirect-acting (metaraminol, ephedrine):** displace the built-up noradrenaline, so can cause a potentially fatal hypertensive crisis. Contraindicated during treatment and for 2 weeks after an irreversible MAO inhibitor, since new enzyme takes 2–3 weeks to form
- **Direct-acting (noradrenaline, adrenaline, phenylephrine):** can be used, but the response can be exaggerated from receptor hypersensitivity, so start low and titrate
- Linezolid also inhibits MAO

![[maoi-sympathomimetics.svg|Indirect sympathomimetics with and without an MAO inhibitor. Nerve terminal, vesicle and receptor adapted from Servier Medical Art, CC BY 4.0]] ^fig-maoi-sympathomimetics

> [!card]- Why can metaraminol cause a hypertensive crisis in a patient on an MAO inhibitor, and what do you use instead?
> Noradrenaline builds up in the nerve terminal when MAO is blocked, and metaraminol displaces it. Use a direct-acting drug such as noradrenaline, starting low and titrating.
> ![[maoi-sympathomimetics.svg|Indirect sympathomimetics with and without an MAO inhibitor]]
> %% anki: 1798460784001 %%

# Noradrenaline

> [!NOTE] Noradrenaline
> 0.01-3 mcg/kg/min IV infusion (central line preferred)
> - First line vasopressor in distributive and most forms of shock
> - Predominantly $\alpha_{1}$ agonist with some $\beta_{1}$ ⇒ ↑ SVR and mild ↑ HR/CO
> 	- Also produces coronary vasodilation → ↑ coronary blood flow
> - Can be run peripherally short-term (forearm or antecubital) at low doses while CVC inserted
> 
> 
> ![[noradrenaline.svg]]

^noradrenaline

## Doses
- Generally start at 8-12 mcg/min and titrate to MAP in steps of 2-4 mcg/min with a usual range of 1-20 mcg/min
- Adjust in patients who are on MAOi or TCAs as severe hypertensive episodes can be precipitated
## Mechanism
- Catecholamine with no substituent on the amine, so it favours $\alpha$ receptors, see [[Catecholamine Structure]]
- $\alpha_1$ ($G_q$): vasoconstriction
- $\beta_1$ ($G_s$): some inotropy and chronotropy

## Presentation
- 1 mg/mL (1:1000) ampoules of 2 mL and 4 mL, labelled as noradrenaline base. Always diluted
- Single strength here is 6 mg in 100 mL of glucose 5%, so 6 mL of the 1 mg/mL ampoules (one 4 mL and one 2 mL). This makes 1 mL/h = 1 mcg/min
- Start at 8–12 mcg/min and titrate to MAP in steps of 2–4 mcg/min, with a usual range of 1–20 mcg/min
- Double and quadruple strength have more drug in the same volume, so they run at a lower rate for the same dose. This means less fluid and fewer bag changes at high doses

| Strength | Noradrenaline in 100 mL | Concentration | 1 mL/h delivers | Rate for 10 mcg/min |
| --- | --- | --- | --- | --- |
| Single | 6 mg | 60 mcg/mL | 1 mcg/min | 10 mL/h |
| Double | 12 mg | 120 mcg/mL | 2 mcg/min | 5 mL/h |
| Quadruple | 24 mg | 240 mcg/mL | 4 mcg/min | 2.5 mL/h |

- "Single strength" differs between hospitals, e.g. 4 mg in 50 mL is 80 mcg/mL, so check the mg and mL on the label and prescribe in mcg/min with the concentration stated
- When changing strength the rate has to change too, and the tubing still holds the old concentration, so use a freshly primed line and follow the unit's changeover procedure
- Incompatible with barbiturates and sodium bicarbonate

> [!card]- Why is noradrenaline made up as 6 mg in 100 mL?
> It gives 60 mcg/mL, so 1 mL/h = 1 mcg/min.
> %% anki: 1798460784905 %%

> [!card]- What happens if you change from single to double strength noradrenaline without changing the rate?
> The dose doubles, because each mL has twice the drug.
> %% anki: 1798460785882 %%

## Kinetics
- **A:** Noradrenaline undergoes significant first-pass metabolism and is inactive when administered orally
- **D:** $V_D$ is 0.09–0.4 L/kg
- **M:** oxidative deamination to the aldehyde by mitochondrial monoamine oxidase (liver, brain and kidney, see [[Enzymes]]; methylation by cytoplasmic catechol-O-methyl transferase (COMT) to normetanephrine
- **E:** 5% of an administered dose is excreted unchanged; clearance is 27.9-100 mL/min/kg and $t_{\frac{1}{2}}$ is 0.57-2.4 minutes

## Effects
- **CNS:** catechol hydroxyl groups keep it out of the CNS; ↓ cerebral blood flow and oxygen consumption
- **CVS:** ↑ SVR, ↑ venous tone and MSFP, mild ↑ HR and CO, ↑ coronary blood flow
- **Resp:** Slight ↑ minute volume and bronchodilation
- **Other:** ↓ hepatic, splanchnic and renal blood flow but GFR is well maintained
	- Increases contractility of pregnant uterus which may lead to fetal bradycardia and asphyxia
# Metaraminol

> [!NOTE] Metaraminol
> Bolus: 0.5-2 mg IV PRN | Infusion: 15-30 mg in 500 mL at 15-60 mL/hr
> - Predominantly $\alpha_{1}$ agonist; also causes indirect noradrenaline release
> - Used widely in peri-operative setting and as bridge vasopressor pre-noradrenaline
> - Can be given peripherally; suitable in ward or theatre setting
> - Tachyphylaxis with prolonged use
> - Also ↑ coronary blood flow, pulmonary artery pressure and PVR
> - Lasts 20–60 min, longer than phenylephrine
> - Reflex bradycardia can occur - treat with atropine
> - Less titratable than noradrenaline infusion
> 
> 
> ![[metaraminol.svg]]

^metaraminol

## Doses
| Context | Dose                                                   | Notes |
| ------- | ------------------------------------------------------ | ----- |
| RSI     | See [[Rapid Sequence Intubation#Drugs and Doses\|RSI]] |       |

- **Weight basis:** [gap]
- **Adjust in:** [gap]
- **Monitor:** [gap]

## Mechanism
- Direct $\alpha_1$ agonist
- Also releases stored noradrenaline, so the effect fades as stores deplete

## Kinetics
- **A:** [gap]
- **D:** [gap]
- **M:** [gap]
- **E:** [gap]

## Effects
- **CNS:** [gap]
- **CVS:** ↑ SVR, ↑ coronary blood flow, ↑ pulmonary artery pressure and PVR, reflex ↓ HR
- **Resp:** [gap]
- **Other:** [gap]

## Adverse
- Reflex bradycardia
- Tachyphylaxis
- Hypertensive crisis with MAO inhibitors, as it's partly indirect-acting

## Reversal
- [gap: overdose and extravasation]

# Ephedrine

> [!NOTE] Ephedrine
> Bolus: 
> - Mixed-acting: direct $\alpha$ and $\beta$ agonist, also releases noradrenaline from nerve terminals
> - ↑ HR, ↑ cardiac output, ↑ BP, ↑ coronary blood flow, bronchodilation
> - Tachyphylaxis with repeated doses as noradrenaline stores deplete

^ephedrine

## Mechanism
- Direct $\alpha$ and $\beta$ agonist
- Also releases noradrenaline from nerve terminals
- The α-methyl group blocks breakdown by MAO, see [[Catecholamine Structure]]

## Effects
- **CNS:** crosses into the CNS; [gap: effect]
- **CVS:** ↑ HR, ↑ CO, ↑ BP, ↑ coronary blood flow
- **Resp:** bronchodilation
- **Other:** [gap]

# Adrenaline

> [!NOTE] Adrenaline
> Anaphylaxis: 0.3-0.5 mg IM (thigh) | Shock infusion: 0.01-1 mcg/kg/min IV
> - Anaphylaxis: IM adrenaline (Epipen 0.3 mg or ampoule 1:1000) is the drug of first choice
> - Septic shock: Second agent alongside noradrenaline when additional inotropic support needed; associated with increased lactate that does not reflect true worsening
> - Cardiogenic shock: Adrenaline has more arrhythmogenic risk than other inotropes
> - Cardiac arrest: 1 mg IV every alternate loop
> - Low dose: β effects predominate; high dose: α vasoconstriction predominates
> 
> 
> ![[adrenaline.svg]]

^adrenaline

> [!cloze]
> Adrenaline is ==β==-predominant at low doses and ==α==-predominant at high doses.
> %% cloze: 1 1 %%
> %% anki: 1798460786784 %%

## Doses
| Context | Dose | Notes |
| ------- | ---- | ----- |
| Cardiac arrest | See [[Drugs in Cardiac Arrest#Adrenaline\|Drugs in Cardiac Arrest]] | Includes the paediatric dose |
| Push-dose for RSI | See [[Rapid Sequence Intubation#Drugs and Doses\|RSI]] | |

- **Weight basis:** [gap]
- **Adjust in:** [gap]
- **Monitor:** [gap]

## Mechanism
- Catecholamine with a methyl group on the amine, so it acts on both $\alpha$ and $\beta$ receptors, see [[Catecholamine Structure]]
- $\beta$ effects ($G_s$) predominate at low doses and $\alpha_1$ vasoconstriction ($G_q$) at high doses

## Presentation
- 1 mg ampoules: 1:1000 (1 mg/mL) and 1:10,000 (0.1 mg/mL)
- [gap: pH, additives, storage]

## Kinetics
- **A:** [gap]
- **D:** [gap]
- **M:** monoamine oxidase, see [[Enzymes]]; [gap: site, COMT, metabolites]
- **E:** [gap]

## Effects
- **CNS:** catechol hydroxyl groups keep it out of the CNS
- **CVS:** ↑ contractility, ↑ HR, ↑ venous tone; SVR [gap: direction at low dose], ↑ at high doses
- **Resp:** [gap]
- **Other:** ↑ lactate

## Adverse
- Arrhythmias, more than other inotropes in cardiogenic shock
- ↑ lactate that doesn't reflect worsening shock
- Incompatible with sodium bicarbonate in the same line

## Reversal
- [gap: overdose and extravasation]

# Vasopressin

> [!NOTE] Vasopressin (argipressin)
> 0.6–2.4 units/h IV infusion (0.01–0.04 units/min), usually run at a fixed rate rather than titrated
> - $V_1$ ($G_q$): vasoconstriction. $V_2$ ($G_s$): aquaporin insertion in the collecting duct, so water retention
> - Second agent in septic shock when noradrenaline is escalating, commonly at 0.25–0.5 mcg/kg/min
> - Works through a different receptor to the catecholamines, so it's noradrenaline-sparing
> - Raises pulmonary artery pressure much less than catecholamines, so useful with a struggling RV
> - No inotropy, so the rise in SVR can drop cardiac output if the LV is failing
> - Half-life 17–35 min, so changes take a while to show
> - Risk: digital, mesenteric and coronary ischaemia, more so at higher doses; hyponatraemia

^vasopressin

> [!card]- When and why do you add vasopressin in septic shock?
> When noradrenaline is escalating (commonly 0.25–0.5 mcg/kg/min). It constricts through $V_1$ rather than $\alpha_1$, so it spares noradrenaline.
> %% anki: 1798460787804 %%

> [!cloze]
> Vasopressin runs at ==0.6–2.4== units/h, usually at a fixed rate.
> %% anki: 1798460788737 %%

> [!card]- Why is vasopressin a poor choice on its own in cardiogenic shock?
> It raises SVR with no inotropy, so a failing LV faces more afterload and cardiac output can fall.
> %% anki: 1798460789657 %%

## Doses
- **Weight basis:** none, as it runs in units/h
- **Adjust in:** [gap]
- **Monitor:** [gap]

## Mechanism
- $V_1$ ($G_q$): vasoconstriction
- $V_2$ ($G_s$): aquaporin insertion in the collecting duct

## Presentation
- [gap: ampoule strength, dilution, storage]

## Kinetics
- **A:** [gap]
- **D:** [gap]
- **M:** [gap]
- **E:** [gap]

## Effects
- **CNS:** [gap]
- **CVS:** ↑ SVR with no inotropy, so CO can ↓ if the LV is failing; much less ↑ in pulmonary artery pressure than catecholamines
- **Resp:** [gap]
- **Other:** ↑ water reabsorption

## Adverse
- Digital, mesenteric and coronary ischaemia
- Hyponatraemia

## Reversal
- [gap: overdose and extravasation]

# Terlipressin

> [!NOTE] Terlipressin
> Bolus: 0.85–2.5 mg IV bolus q4–6h | Infusion: 1.3–5 mg/24h 
> - $V_{1}$ receptor agonist (smooth muscle vasoconstriction)
> - Hepatorenal syndrome type 1: terlipressin + albumin is first line
> - Variceal bleeding: 2mg IV bolus then 1 mg q4-6h for up to 5 days
> - Has been used in refractory septic shock as a noradrenaline-sparing agent (off-label in Australia), but the 2026 Surviving Sepsis guideline suggests against it. Vasopressin is the one to add
> - Risk: digital/skin ischaemia, bradycardia, mesenteric ischaemia — monitor carefully
> - Avoid in ischaemic heart disease, peripheral vascular disease

^terlipressin

## Doses
- **Weight basis:** [gap]
- **Adjust in:** [gap]
- **Monitor:** [gap]

## Mechanism
- $V_1$ ($G_q$) agonist: vasoconstriction
- Same as vasopressin except: [gap]

## Kinetics
- **A:** [gap]
- **D:** [gap]
- **M:** [gap]
- **E:** [gap]

## Effects
- **CNS:** [gap]
- **CVS:** ↑ SVR, ↓ HR
- **Resp:** [gap]
- **Other:** [gap]

## Adverse
- Digital, skin and mesenteric ischaemia
- Bradycardia
- Avoid in ischaemic heart disease and peripheral vascular disease

## Reversal
- [gap: overdose and extravasation]

# Dobutamine

> [!NOTE] Dobutamine
> 2–20 mcg/kg/min IV infusion
> - $\beta_{1}$ and $\beta_{2}$ agonist - positive inotropy, chronotropy; reduces SVR (vasodilatory)
> - Used in cardiogenic shock with adequate MAP (often combined with noradrenaline)
> - Risk of tachycardia and arrhythmia; may worsen hypotension in true hypovolaemia
> ![[dobutamine.svg]]

^dobutamine

## Doses
- **Weight basis:** [gap]
- **Adjust in:** [gap]
- **Monitor:** [gap]

## Mechanism
- $\beta_1$ ($G_s$): ↑ cAMP, so ↑ contractility and ↑ HR
- $\beta_2$ ($G_s$): ↑ cAMP in vascular smooth muscle, so vasodilation

## Kinetics
- **A:** [gap]
- **D:** [gap]
- **M:** [gap]
- **E:** [gap]

## Effects
- **CNS:** [gap]
- **CVS:** ↑ contractility, ↑ HR, ↓ SVR; BP can ↓
- **Resp:** [gap]
- **Other:** [gap]

## Adverse
- Tachycardia and arrhythmia
- Hypotension, especially in hypovolaemia

## Reversal
- [gap: overdose and extravasation]

# Milrinone

> [!NOTE] Milrinone
> 0.125–0.75 mcg/kg/min IV (load: 25–50 mcg/kg over 10 min, often omitted)
> - Used in cardiogenic shock, especially post-cardiac surgery or when β-receptor downregulation limits dobutamine effect
> - Useful in pulmonary hypertension (reduces PVR)
> - Longer half-life — effects accumulate, harder to titrate; prolonged hypotension if overdosed
> - Renally cleared — dose-reduce in AKI

^milrinone

## Doses
- **Weight basis:** [gap]
- **Adjust in:** renal impairment
- **Monitor:** [gap]

## Mechanism
- PDE3 inhibitor: blocks cAMP breakdown, so it doesn't need the $\beta$ receptor
- ↑ cAMP raises contractility in the heart and relaxes vascular smooth muscle

## Presentation
- [gap: ampoule strength, dilution, storage]

## Kinetics
- **A:** [gap]
- **D:** [gap]
- **M:** [gap]
- **E:** renal, so it accumulates in AKI; [gap: half-life, clearance]

## Effects
- **CNS:** [gap]
- **CVS:** ↑ contractility, ↓ SVR, ↓ PVR
- **Resp:** [gap]
- **Other:** [gap]

## Adverse
- Prolonged hypotension if overdosed, as the effect is slow to wear off

## Reversal
- [gap: overdose and extravasation]

# Phenylephrine

> [!NOTE] Phenylephrine
> Bolus 50–200 mcg IV | Infusion 10–300 mcg/min
> - Pure α₁ agonist — vasoconstriction without inotropic effect
> - Useful in tachycardia-associated shock where noradrenaline's β₁ effect is undesirable (e.g., HOCM, AF with fast ventricular rate)
> - Reflex bradycardia — use cautiously in bradycardic patients
> - Can worsen cardiogenic shock by increasing afterload without supporting cardiac output
> 
> 
> ![[phenylephrine.svg]]

^phenylephrine

> [!cloze]
> Phenylephrine raises BP by pure α1 vasoconstriction, so it can cause a ==reflex bradycardia==.
> %% anki: 1798460790591 %%

## Mechanism
- Pure $\alpha_1$ ($G_q$) agonist, direct-acting only

## Effects
- **CNS:** [gap]
- **CVS:** ↑ SVR, reflex ↓ HR; CO can ↓ from the afterload with no inotropy
- **Resp:** [gap]
- **Other:** [gap]

# Sources
- [Vasopressors — ICU One Pager](https://onepagericu.com/vasopressors)
- [Vasopressin - Deranged Physiology](https://derangedphysiology.com/main/cicm-primary-exam/cardiovascular-system/Chapter-978/vasopressin)
- [Vasopressin (argipressin) - Safer Care Victoria](https://www.safercare.vic.gov.au/clinical-guidance/critical-care/vasopressin-argipressin)
- [Surviving Sepsis Campaign adult guidelines 2026](https://survivingsepsis.org/guidelines/adult-patients)
- [Anaesthesia and Psychiatric Drugs Part 1: Antidepressants - Anaesthesia Tutorial of the Week 164](https://resources.wfsahq.org/wp-content/uploads/164_english-1.pdf)
- [Tranylcypromine - UKCPA Handbook of Perioperative Medicines](https://periop-handbook.ukclinicalpharmacy.org/drug/tranylcypromine/)
- [Metaraminol • LITFL](https://litfl.com/metaraminol/)
