---
date: 2027-01-01
Rotations:
  - "[[Emergency Medicine]]"
  - "[[Intensive Care Unit]]"
slides: true
---
![[Pasted image 20270101121233.png|Fluid responsiveness and tolerance. Nick Mark, ICU One Pager, CC BY-SA 3.0.]]

- Most healthy individuals and stable hospitalized patients have native preload reserve and will show positive fluid responsiveness on a PLR or dynamic test
- Being "responsive" does not automatically mean a patient _needs_ volume
- **The Unified Framework**:
	1. Use **Static Indices** (physical exam markers, lactate, basic static ultrasound) as a screening tool to establish a high **pre-test probability** of shock or tissue hypoperfusion
	2. Once a perfusion deficit is confirmed, deploy **Dynamic Science** (PLR, EEOT, PPV, or echo stroke volume calculations) to confirm if a fluid bolus will successfully increase cardiac output or if you must switch to early vasoactive medications


![[fluid-bolus-decision.svg|Three questions before a fluid bolus]] ^fig-fluid-bolus-decision

- Fluid responsiveness is 10-15% increase in cardiac output in response to a fluid challenge (500 mL of crystalloid over 10-15 minutes) or pre-load augmentation manoeuvre
- Not the same as needing fluid:
	- **Is the patient fluid responsive?** (Will CO rise with fluid?)
	- **Does the patient need fluid?** (Is tissue perfusion inadequate and likely to improve with more preload?)
- Clinical parameters (e.g. hourly urine output and MAP) tend to lag and do not reliably predict fluid responsiveness
![[frank-starling-fluid.svg|The same bolus on the steep and flat parts of the Frank-Starling curve, with risk of pulmonary oedema]] ^fig-frank-starling-fluid

> [!card]- What are the three questions to ask before giving a fluid bolus?
> Do they need it (hypoperfused)? Will they respond (CO up by ≥ 10%)? Will they tolerate it (lungs, RV)?
> %% anki: 1798462481444 %%

# When to Stop
- Perfusion has recovered (CRT, lactate, mental state, urine output)
- The last bolus didn't improve the patient
- They're no longer fluid responsive
- Signs of harm: new B-lines, rising oxygen needs, a dilating RV

> [!card]- When do you stop giving fluid in shock?
> Perfusion has recovered, the last bolus didn't help, they're no longer responsive, or there are signs of harm (new B-lines, rising oxygen needs, a dilating RV).
> %% anki: 1798462481532 %%

# Fluid Tolerance
 - Fluid tolerance is the absence of harm (e.g. pulmonary oedema) when fluid is administered
## Pulmonary A vs B Line Pattern
- Sonographic lung changes precede other signs of volume overload
- An A-line predominant lung US pattern suggests fluid tolerance (see [[Lung POCUS]])
# Measures
- There exists dynamic and static measures
	- Dynamic measures rely on the respiratory cycle and how it affects cardiac preload but generally require mechanical ventilation
		- Increasing intrathoracic pressure with positive pressure (mechanical ventilation) → ↓ venous return → ↑ RV afterload → ↓ LV filling
	- Static measures do not require this
- Generally dynamic predictors are better than static predictors (e.g. CVP, PCWP, RAP/LVEDP)
- Some measures can predict fluid responsiveness in isolation but some need to be combined with a challenge; with the level of evidence varying for each combination (see ICU one pager in sources)

![[fluid-test-choice.svg|Choosing a test of fluid responsiveness. The swing tests also need normal abdominal pressure and no RV dysfunction.]] ^fig-fluid-test-choice

## Pulse Pressure Variation
- Swing of the A-line
- Requirements
	- Sinus rhythm without significant ectopy
	- Normal abdominal pressure
	- No RV dysfunction
	- Synchronous with the ventilator (mechanically ventilated without spontaneous breaths)
	- Receiving 8mL/kg of tidal volume
	- PEEP of 5-10 cm of $\ce{H2O}$
	- Closed chest (open chest post-cardiotomy invalidates)
- PPV > 12% means the patient is probably fluid responsive

![[pulse-pressure-variation.svg|Pulse pressure variation over the ventilator cycle]] ^fig-pulse-pressure-variation

- A positive pressure breath squeezes blood out of the pulmonary veins into the LV, so pulse pressure peaks in inspiration. It also cuts venous return to the RV, which reaches the LV a few beats later, so pulse pressure is lowest in expiration
- Do not mistake pulsus paradoxus for fluid responsiveness
	- **Pulsus paradoxus:** systolic falls >10 mmHg on inspiration in a spontaneously breathing patient; seen in tamponade, severe asthma/COPD, and sometimes hypovolaemia or massive PE

> [!card]- What has to be true before you can trust PPV?
> Sinus rhythm, fully ventilated with no spontaneous breaths, tidal volume 8 mL/kg, closed chest, normal abdominal pressure and no RV dysfunction.
> %% anki: 1798462481633 %%

> [!cloze]
> A PPV above ==12==% suggests the patient is fluid responsive.
> %% anki: 1798462481734 %%


## Pulse Contour Cardiac Output
- Computer uses some proprietary formulas to analyse the waveform of the arterial line to estimate stroke volume variation or cardiac output (e.g. FloTrac, LiDCO, PiCCO)
- **Stroke volume variation (SVV)** is the swing in stroke volume with each ventilator breath. It works the same way as PPV
	- SVV > 13% suggests the patient is fluid responsive, although the threshold varies by device
	- Needs the same conditions as PPV, so it's unreliable with spontaneous breaths, arrhythmias or an open chest
- The cardiac output reading itself can be used in spontaneously breathing patients (e.g. before and after a passive leg raise)

> [!card]- When is stroke volume variation unreliable?
> Spontaneous breaths, arrhythmias or an open chest, as for PPV.
> %% anki: 1798462481839 %%

## Thermodilution Measurement of Cardiac Output or Index
- Pulmonary artery catheter used to inject cold saline proximally and measure temperature distally. Formulas are then used to calculate the amount of blood required to dilute the cold bolus based on the temperature to figure out cardiac output and index
- A 10-15% increase in cardiac output/index before & after a challenge
- Considered the gold standard but limited by potential causes of error:
	- Catheter malposition
	- Variation in injectate temperature
	- Shunt
	- Very low cardiac output
	- Valvulopathy
## IVC Size & Distensibility Index
- Positive intrathoracic pressure during inhalation (mechanical ventilation) causes IVC to become larger and on releasing, IVC returns to normal size
- [LITFL](https://litfl.com/the-dark-art-of-ivc-ultrasound/) seems to suggest that this is not a great measure despite how commonly it may be used
- Requirements
	- Sinus rhythm
	- Normal abdominal pressure
	- No RV dysfunction or pulmonary hypertension 
	- Synchronous with the ventilator
	- Receiving 8mL/kg of tidal volume
	- PEEP of 5-10 cm of $\ce{H2O}$
- Use a curvilinear or phased array probe placed in the subxiphoid area measuring the IVC in long-axis view
- Use M-mode to track the size of the IVC over time at ~2cm caudal to the RA-IVC junction

![[fluid-ivc.svg|IVC in the long axis, with the M-mode line about 2 cm from the right atrium. Scans by Lee and Chin, World J Crit Care Med 2026 (long axis) and Fu et al., BMJ Open 2025 (M-mode), CC BY-NC 4.0, cropped with labels added.]] ^fig-fluid-ivc

- In spontaneously breathing patients using the collapsibility index
	- Measured in the subxiphoid view 
	- Collapsibility > 50% suggests fluid responsiveness
	- Collapsibility <15-20% suggests volume overload/non-responsiveness
	- IVC < 2.1 cm with > 50% collapsibility suggests relative hypovolaemia
	- IVC > 2.1 cm with < 50% collapsibility suggests volume overload or high right sided pressures
$$
\text{IVC collapsibility}=\frac{\text{IVC}_{\text{max}}-\text{IVC}_{\text{min}}}{\text{IVC}_{\text{max}}}\times 100\%
$$
- In mechanically ventilated patients use the distensibility index
	- Distensibility >18% predicts fluid responsiveness
$$
\text{IVC distensibility}=\frac{\text{IVC}_{\text{max}}-\text{IVC}_{\text{min}}}{\text{IVC}_{\text{min}}}\times 100\%
$$

## Sub-Aortic Peak Velocity
- Obtain an apical 5 chamber view (4-chamber view tilted anteriorly to see the LVOT)

![[apical+5+normal.gif|Normal apical five chamber view. The POCUS Atlas, CC BY-NC 4.0.]]

- Requirements
	- Sinus rhythm
	- Normal abdominal pressure
	- No RV dysfunction
	- Synchronous with the ventilator
	- Receiving 8mL/kg of tidal volume
	- PEEP of 5-10 cm of $\ce{H2O}$
- Place a pulse wave doppler in the LVOT

![[fluid-lvot-doppler.svg|Sample gate in the LVOT in the apical five chamber view. Scan from The POCUS Atlas, CC BY-NC 4.0, cropped with labels and an approximate Doppler line added.]] ^fig-fluid-lvot-doppler

- Review peak velocity difference between highest and minimum

![[fluid-peak-velocity.svg|Peak velocity in the LVOT over a ventilator breath. Scan by Camargo et al., Physiological Reports 2026, CC BY 4.0, cropped.]] ^fig-fluid-peak-velocity

$$
\frac{\text{Maximum}-\text{Minimum}}{\text{Average}}>12 \%
$$
- More than 12% predicts fluid responsiveness

## LVOT VTI
- Conceptual framework
	- The Left Ventricular Outflow Tract (LVOT) is modeled as a geometric cylinder
	- The volume of blood propelled through this cylinder during a single systole represents one Stroke Volume (SV)
		- To determine the volume of this cylinder, the clinician must solve for two metrics: the **width** (diameter) of the cylinder and the **height** (stroke distance) of the blood column

![[fluid-lvot-vti.svg|Stroke volume from the LVOT diameter and VTI. Scans by Hannah Kopinski, Lindsay Davis and Matthew Riscinti, The POCUS Atlas, CC BY-NC 4.0 (diameter) and Çermikli et al., Life 2026, CC BY 4.0 (VTI), cropped with labels and an approximate diameter added.]] ^fig-fluid-lvot-vti

1. Measure cylinder width (LVOT diameter)
	- Freeze the ultrasound frame precisely at **mid-systole** when the aortic valve leaflets are completely open
	- Zoom in specifically on the LVOT area to optimise spatial resolution
	- Carefully measure the diameter of the LVOT from the white inner edge to the opposite white inner edge (inner-to-inner border), parallel to the aortic valve plane
2. Measure cylinder height (stroke distance via VTI)
	- Obtain an apical 5 chamber view 
	- Activate **Pulse Wave (PW) Doppler** and position the sample gate within the LVOT, just proximal to the aortic valve annulus ([[#^fig-fluid-lvot-doppler|Figure]])
	- Obtain a clean spectral Doppler tracing
		- This will display a series of inverted, envelope-like waveforms reflecting blood flowing away from the probe
	- Caliper-trace the perimeter of these waveforms across a few cardiac cycles (note some machines can do auto VTI tracing and calculate the LVOT VTI for you); normal VTI measurement is 18-22 cm
		- LVOT VTI < 18cm suggests reduced cardiac output shock (e.g. cardiogenic, obstructive, hypovolaemic)
		- LVOT VTI ≥18cm suggests normal or increased cardiac output (e.g. early distributive or septic shock)
	- The ultrasound machine automatically integrates the velocity over time to calculate the **Velocity Time Integral (VTI)**, which is displayed in centimetres
		- This represents the total distance the red blood cells travel in one beat (cylinder height)
3. Calculation and dynamic application
	- Deriving stroke volume using the formula $\text{Stroke Volume}=\pi \times\left( \frac{\text{LVOT Diameter}}{2} \right)^2\times \text{LVOT VTI}$ 
	- Assessing fluid responsiveness:
		- Calculate the baseline SV and re-evaluate it during a dynamic manoeuvre like a passive leg raise or a mini fluid challenge
		- A **≥ 12% increase in Stroke Volume** indicates a positive response, demonstrating that the patient has preload reserve and is likely to respond to fluid
		- If the increase is **< 12%**, the patient is on the flat portion of the Frank-Starling curve; withhold fluids and look toward vasopressors or inotropes instead
## Carotid VTI
- Can use a linear probe
- Find the common carotid artery in short axis view
- Switch to the long axis view with the widening proximal to the common carotid bifurcation (carotid bulb) in view
- Find a picture at systole (when the artery is at its widest diameter); freeze the view and scroll through the images
- Measure the width of the carotid artery within 1cm proximal to the carotid bulb
- Where there is significant plaque, you can use colour doppler to tell the boundaries of the lumen

![[carotid-diameter.svg|Carotid diameter, measured just proximal to the bulb. Scans by Abdelmageed et al., Frontiers in Neurology 2026 (left) and Nan et al., Frontiers in Endocrinology 2026 (right), CC BY 4.0, cropped with labels added.]] ^fig-carotid-diameter

- Place the gate of the pulse wave doppler at the centre of the carotid artery
- Adjust the correction angle so that it is parallel to the carotid artery, but the angle between the steering angle and the correction angle should be <60°
	- If >60° should adjust the steering angle so the angle is <60°

![[carotid-angle.svg|Doppler angle in the carotid artery. Scan by Srivastava et al., Journal of Clinical Medicine 2025, CC BY 4.0, cropped with labels added.]] ^fig-carotid-angle

- Activate pulse wave doppler and determine VTI
- Calculate carotid blood flow with the formula:
$$
\text{Carotid Blood Flow}=\text{VTI}\times \pi \times\left( \frac{\text{Carotid Diameter}}{2} \right)^2\times \text{Heart Rate}
$$
- A cut off of 20% increase with passive leg raise is used
## Carotid Flow Time
- Obtain pulse wave doppler of the carotid artery (as above in carotid VTI)
- Find the start of systole, start of the dicrotic notch and where the cycle ends

![[carotid-flow-time.svg|Systole time and cycle time on the carotid Doppler trace. Scans by Ma et al., Critical Ultrasound Journal 2017, CC BY 4.0, cropped.]] ^fig-carotid-flow-time

- Calculate carotid flow time with the formula:
$$
\text{Carotid Flow Time}=\frac{\text{Systole Time}}{\sqrt{ \text{Cycle Time} }}
$$
## Respiration Variation in Carotid Peak Systolic Velocity

![[Pasted image 20260613165653.png|Variation in carotid peak systolic velocity, 14% in this example. Ibarra-Estrada et al., Critical Ultrasound Journal 2015, CC BY 4.0, cropped.]]

- Will need to change the sweep speed to capture more cycles with respiration and scale so that it is easier to measure the peak velocity
- Given by equation:
$$
\frac{\text{Peak Systolic Velocity}_{\text{max}}-\text{Peak Systolic Velocity}_{\text{min}}}{\text{Mean}(\text{Peak Systolic Velocity}_{\text{max}},\text{Peak Systolic Velocity}_{\text{min}})}
$$
- A cut-off of 14% is used to predict fluid responsiveness
## Change in CVP

![[cvp-fluid-challenge.svg|The same bolus raises CVP a little on the flat part of the curve and a lot on the steep part.]] ^fig-cvp-fluid-challenge

- Measure the change in CVP before and 5 minutes after a bolus of fluid, a change of
	- 0-3 mmHg suggests preload is low (i.e. underfilled, high compliance)
	- 3-5 mmHg suggests preload is normal
	- 5-7 mmHg suggests preload is high (i.e. overfilled, low compliance)
## End Tidal $\ce{CO2}$
- An increase in cardiac output causes increased delivery of $\ce{CO2}$ to the lungs thereby increasing exhaled $\ce{CO2}$
- A $\Delta \text{ET}\ce{CO2}$ ≥ 5% with passive leg raise predicts fluid responsiveness whereas a $\Delta \text{ET}\ce{CO2}$ < 2 mmHg suggests unlikely fluid responsive
- Does not work well with the micro-bolus challenge
# Challenges
## Passive leg raise
- Method
	- Start with the patient semi-recumbent at 45°
	- Raise legs to 45° while simultaneously lowering the torso to flat (starting flat moves less blood, since only the legs contribute)
	- This transfers ~300 mL of venous blood from the lower limbs into the central circulation — an autologous, reversible fluid challenge
	- Assess CO or a surrogate at baseline and at **60–90 seconds** after position change (effect is transient)
	- Return patient to original position — the effect is fully reversible

![[passive-leg-raise.svg|Passive leg raise, starting semi-recumbent so blood from the torso contributes as well as the legs]] ^fig-passive-leg-raise

- Positive: ≥10% increase in cardiac output (e.g. measured with LVOT VTI, carotid VTI etc.)
- Limitations
	- Cannot be performed if: raised intracranial pressure, unstable pelvic/femoral fractures, intra-abdominal hypertension (may not transfer adequate volume)
	- Requires real-time CO measurement — qualitative BP change alone is insufficient
	- Must measure CO response within 60–90 seconds (effect wanes)
- Advantages
	- Don’t have to be in sinus rhythm and don’t have to be mechanically ventilated

> [!card]- How do you do a passive leg raise, and what counts as positive?
> From 45° semi-recumbent, drop the torso flat and raise the legs to 45°. Positive is a ≥ 10% rise in cardiac output (e.g. LVOT VTI) within 60–90 seconds. BP alone isn't enough.
> %% anki: 1798462481962 %%

## Mini-Bolus & Micro Bolus
- Technique: Give 100 mL of crystalloid over 1 minute and assess CO response (via arterial PP or POCUS VTI)
- Positive: ≥6% increase in PP or VTI → likely fluid responsive
## High PEEP Challenge
- Increasing PEEP can identify fluid responsiveness by identifying a decrease in MAP
- Increase PEEP from 10 to 20 cm $\ce{H2O}$ for 1 minute while continuously measuring cardiac output and MAP
- A 8% decrease in MAP or 10% decrease in cardiac output suggests fluid responsiveness
## End Expiratory Occlusion Test
- Perform an expiratory pause for 15s
- Look for a rise in cardiac output or pulse pressure of ≥5%, which predicts fluid responsiveness
- Requires
	- Mechanical ventilation at 8 mL/kg tidal volume
	- A patient who is able to tolerate 15 seconds of apnoea
	- Continuous cardiac output measurement
- Patients can be breathing above the ventilator and don’t have to be sinus rhythm
# Sources
- [Haney Mallemat The Art and Science of Fluid Responsiveness - YouTube](https://www.youtube.com/watch?v=HdT6T65dUP0)
- [How to use the LVOT VTI to determine fluid responsiveness for the critically ill patient - YouTube](http://www.youtube.com/watch?v=B4bt76CaZFk)
- [LVOT VTI Explained Clearly \| Master Cardiac Output with Bedside Ultrasound POCUS \| 2026 - YouTube](https://www.youtube.com/watch?v=aRlTgP3BdYQ)
- [Ultrasound Podcast - CAROTID VTI PASSIVE LEG RAISE FOR VOLUME RESPONSIVENESS. - YouTube](https://www.youtube.com/watch?v=ML_3w7UUIls)
- [Fluid Responsiveness • LITFL • CCC Resuscitation](https://litfl.com/fluid-responsiveness/)
- [Fluid Responsiveness - Crit IQ](https://www.youtube.com/watch?v=hPobftCnOBA&t=18s)
- [Fluid resuscitation and assessment of fluid responsiveness](https://derangedphysiology.com/main/required-reading/intensive-care-procedures/Chapter-2411/fluid-resuscitation-and-assessment-fluid-responsiveness)
- Singh, A., Srinivasan, S. (2024). Understanding Heart-Lung Interactions: Concepts of Fluid Responsiveness. In: Malbrain, M.L., Wong, A., Nasa, P., Ghosh, S. (eds) Rational Use of Intravenous Fluids in Critically Ill Patients. Springer, Cham. https://doi.org/10.1007/978-3-031-42205-8_5
- [Fluid Responsiveness - could this hemodynamically unstable patient respond to IV fluids? — ICU One Pager](https://onepagericu.com/fluid-responsiveness)