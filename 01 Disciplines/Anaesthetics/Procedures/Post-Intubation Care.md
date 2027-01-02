---
Rotations:
  - "[[Intensive Care Unit]]"
  - "[[Anaesthetics]]"
  - "[[Emergency Medicine]]"
date: 2027-01-02
anki-deck: ICU Clinical
---
- Bedside version: [[Post-Intubation Checklist]]
# Bundle
1. Waveform ETCO₂
2. Secure the tube and record the depth
3. Analgesia then sedation
4. Orogastric tube
5. Chest X-ray
6. Initial ventilator settings
7. Plan for hypotension

- The order is for recall: the ventilator is connected early, and the hypotension plan starts before induction

![[post-intubation-bundle.svg|Post-intubation bundle, with the plan for hypotension running alongside from induction]] ^fig-post-intubation-bundle

> [!card]- What are the seven steps of the post-intubation bundle?
> Waveform ETCO₂ → secure and record depth → analgesia then sedation → orogastric tube → chest X-ray → initial ventilator settings → plan for hypotension
> ![[post-intubation-bundle.svg|Post-intubation bundle]]
> %% anki: 1798543371384 %%

# Confirm Placement
- Sustained exhaled CO₂ needs all four [@chrimesPreventingUnrecognisedOesophageal2022]:
	- Rises on exhalation and falls on inspiration
	- Consistent or increasing over at least 7 breaths
	- Peak > 7.5 mmHg (1 kPa) above baseline
	- Clinically appropriate reading
- If not met, the default is to remove the tube and oxygenate by facemask or SGA
	- If removal is dangerous, repeat laryngoscopy straight away, by video where possible, plus a second valid technique (bronchoscopy, ultrasound or oesophageal detector device)
	- Clinical examination doesn't exclude oesophageal intubation
	- Cardiac arrest doesn't explain a flat trace if compressions are good
	- A right main bronchus tube still gives a normal waveform

> [!cloze]
> Sustained exhaled CO₂ means a consistent or increasing trace over at least ==7== breaths, peaking more than ==7.5 mmHg== above baseline
> %% anki: 1798543371611 %%

> [!card]- What is the default action if there is no sustained exhaled CO₂ after intubation?
> Remove the tube and oxygenate by facemask or SGA. If removal is dangerous, repeat laryngoscopy straight away plus a second valid technique
> %% anki: 1798543371725 %%

> [!card]- Why doesn't a normal ETCO₂ waveform confirm tube depth?
> A tube in the right main bronchus still gives a normal waveform
> %% anki: 1798543371827 %%

# Secure and Record
- Depth at the upper front teeth is roughly 21 cm in shorter and 23 cm in taller adults
- Cuff pressure 20–30 cmH₂O, measured directly [@kumarMeasuringEndotrachealTube2020]: lower risks aspiration and VAP, higher risks tracheal mucosal injury
- For neuroprotection, see [[Intubation#Securing]]

> [!cloze]
> Rough ETT depth at the upper front teeth is ==21 cm== in shorter adults and ==23 cm== in taller adults
> %% cloze: 1 1 %%
> %% anki: 1798543371930 %%

> [!cloze]
> Target ETT cuff pressure is ==20–30 cmH₂O==
> %% anki: 1798543372025 %%

# Analgesia and Sedation
- Rocuronium outlasts the induction agent, so start promptly: see [[Rapid Sequence Intubation#^fig-rsi-drug-timing|Figure]]
- PRN opioid (e.g. fentanyl) with a propofol infusion

# Orogastric Tube and Imaging
- Orogastric tube if staying intubated, with position confirmed on abdominal X-ray
- Chest X-ray: tip 5 cm (± 1–2 cm) above the carina with the neck neutral

> [!cloze]
> On chest X-ray the ETT tip should sit about ==5 cm== above the carina with the neck neutral
> %% anki: 1798543372133 %%

# Initial Ventilator Settings
- FiO₂ 100%, then reduce to a saturation of about 92–96%
- PEEP 5 cmH₂O if worried about haemodynamics, then up after 5–10 min if tolerated
- Tidal volume 4–8 mL/kg predicted body weight, plateau < 30 cm H₂O [@kilickayaInitialVentilatorSettings2013]
- Adjust minute ventilation to ETCO₂, then check a blood gas
- Continues in [[Ventilator Settings]]

# Hypotension
- Hypotension plan should have been prepared for prior to intubation; consider if fluids or vasopressors are required
- Low PEEP at first and gentle bagging, since high intrathoracic pressure drops the BP

## If the BP Drops After Intubation
- Go to the bedside, and support the BP while looking for the cause
- Most often the induction agent and positive pressure on top of low preload, but requires exclusion of other causes first
- If hypoxic or hard to ventilate, run [[Ventilator Troubleshooting and Alarms#DOPES Mnemonic|DOPES]] first

| Cause                                | Clue                                                           | First action                                                                  |
| ------------------------------------ | -------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Misplaced tube                       | No sustained ETCO₂, or falling SpO₂                            | See [[#Confirm Placement]]                                                    |
| Gas trapping                         | Asthma, COPD or over-bagging; expiratory flow not back to zero | Disconnect from the ventilator and let them exhale, then lower the rate       |
| Tension pneumothorax                 | High airway pressures, unilateral breath sounds                | Ultrasound if time allows, then decompress: see [[Pneumothorax]]              |
| Anaphylaxis                          | Recent rocuronium or suxamethonium; bronchospasm or rash       | Adrenaline: see [[Anaphylaxis]]                                               |
| Induction or sedative drugs          | Soon after a dose                                              | Vasopressor, reduce the sedation                                              |
| Low preload                          | Bleeding, sepsis, dehydration                                  | Fluid or blood, lower PEEP                                                    |
| Worsening acidosis                   | Severe metabolic acidosis before intubation                    | Raise minute ventilation towards what they were doing before, early blood gas |
| RV failure or pulmonary hypertension | Known disease, PE, dilated RV on echo                          | Noradrenaline, correct hypoxia and hypercapnia; fluid is unlikely to help     |
| Tamponade                            | Trauma, anticoagulation, end-stage renal disease               | Echo and urgent drainage                                                      |
| Hyperkalaemia                        | Suxamethonium, rhythm change                                   | Calcium, check potassium: see [[Hyperkalaemia]]                               |

> [!card]- BP drops just after intubation. Which four causes need excluding before blaming the induction agent?
> Misplaced tube, gas trapping, tension pneumothorax, anaphylaxis
> %% anki: 1798865656758 %%

> [!card]- What is the first action for hypotension after intubation in asthma or COPD?
> Disconnect from the ventilator and let them exhale, in case of gas trapping. If the BP doesn't recover, look for a tension pneumothorax
> %% anki: 1798865656864 %%

> [!card]- How is hypotension around intubation planned for?
> Consider vasopressors, use low PEEP at first with gentle bagging, and fluid only if truly hypovolaemic
> %% anki: 1798543372226 %%

# Ongoing Care
- Head of bed 30–45°
- Humidified gas and in-line suction
- Bronchodilators by nebuliser or MDI if needed
- BVM at the bedside, ± PEEP valve, with a plan for ventilator alarms
- Consider stress ulcer prophylaxis, DVT prophylaxis and oral decontamination

> [!cloze]
> After intubation, the head of the bed is raised to ==30–45°==
> %% anki: 1798543372332 %%

# In Theatre (ABCDEF)
- **A:** antimicrobials, given before incision
- **B:** Bair Hugger
- **C:** change ventilator settings
- **D:** drain the stomach with an orogastric or nasogastric tube
- **E:** emesis prevention (e.g. dexamethasone)
- **F:** Fahrenheit/fever: track temperature

> [!card]- What does ABCDEF stand for after intubation in theatre?
> Antimicrobials, Bair Hugger, change ventilator settings, drain the stomach, emesis prevention, Fahrenheit (temperature)
> %% anki: 1798543372429 %%

# Sources
- [Farkas J. IBCC: Intubation for the critically ill patient](https://emcrit.org/ibcc/tube/) Accessed 29/12/2026
- [LITFL: Post-intubation care](https://litfl.com/ccc/post-intubation-care/) Accessed 29/12/2026
- [Chrimes N et al. Preventing unrecognised oesophageal intubation. Anaesthesia 2022](https://pmc.ncbi.nlm.nih.gov/articles/PMC9804892/) Accessed 29/12/2026
- [Kumar CM et al. Measuring endotracheal tube intracuff pressure. J Clin Monit Comput 2020](https://doi.org/10.1007/s10877-020-00501-2) Accessed 29/12/2026
- [Kilickaya O, Gajic O. Initial ventilator settings for critically ill patients. Crit Care 2013](https://pmc.ncbi.nlm.nih.gov/articles/PMC3672640/) Accessed 29/12/2026
- [LITFL: Intubation, hypotension and shock](https://litfl.com/intubation-hypotension-and-shock/) Accessed 02/01/2027
- [REBEL EM: Post intubation hypotension](https://rebelem.com/post-intubation-hypotension-the-ah-shite-mnemonic/) Accessed 02/01/2027
- [EMRA: Post-intubation hemodynamic collapse](https://www.emra.org/emresident/article/post-intubation-hemodynamic-collapse-in-the-critically-ill-patient) Accessed 02/01/2027
- [Althunayyan SM. Shock index as a predictor of post-intubation hypotension and cardiac arrest. Bull Emerg Trauma 2019](https://pmc.ncbi.nlm.nih.gov/articles/PMC6360014/) Accessed 02/01/2027
