---
date: 2026-12-28
aliases:
  - Arterial Pressure Waveform
  - Arterial Line Waveform
Rotations:
  - "[[02 Rotations/Intensive Care Unit|Intensive Care Unit]]"
  - "[[02 Rotations/Anaesthetics|Anaesthetics]]"
tags:
  - cards
---
- See [[Arterial Line]] for insertion and [[Cardiovascular Mechanics]] for what determines the pressures
# Methods of Measurement
## Invasive
- A column of saline connects the blood in the artery to a transducer, which turns the pressure into an electrical signal ([[#^fig-arterial-line-system|Figure]])

![[arterial-line-system.svg|The arterial line system, from catheter to monitor. Artery, fluid bag and monitor adapted from Servier Medical Art, CC BY 4.0]] ^fig-arterial-line-system

- **Catheter:** usually 20G in the radial artery; axillary and femoral lines are longer (15 cm or more)
- **Tubing:** short, stiff and filled with saline, so that little energy is lost between the artery and the transducer
- **Pressure bag:** kept at 300 mmHg, above systolic pressure, so blood doesn't track back and a slow flush (about 3–5 mL/h) keeps the catheter patent
- **Transducer:** the pressure bends a diaphragm, which changes the resistance of a strain gauge in a Wheatstone bridge
- **Fast flush valve:** opens the line to the pressure bag, used for the square wave test below
- Benefits over a cuff: beat-to-beat pressure, the waveform itself, and repeated ABGs without more needles
- Complications: thrombosis (most common), embolisation (e.g. air), infection, bleeding, haematoma, vasospasm, and retroperitoneal bleeding with femoral lines

> [!card]- Why is the flush bag of an arterial line pressurised to 300 mmHg?
> It has to sit above systolic pressure, so blood doesn't track back up the line and a slow continuous flush keeps the catheter patent.
> ![[arterial-line-system.svg|The arterial line system]]
> %% anki: 1798460768581 %%

## Non-Invasive
- [Gap: oscillometric cuff, how it finds MAP and derives systolic and diastolic, and its sources of error]
# Sources of Error
## Level and Zero
- **Zeroing** opens the transducer to air so that atmospheric pressure reads as 0 mmHg
- **Levelling** puts the transducer at the height of the right atrium, the phlebostatic axis (4th intercostal space, mid-axillary line)
- From $\Delta P=\rho g\Delta h$, every 10 cm of height error shifts the reading by about 7.5 mmHg
	- Transducer too low ⇒ reads falsely high
	- Transducer too high ⇒ reads falsely low

> [!cloze]
> An arterial line transducer sitting 10 cm too low reads falsely ==high== by about ==7.5== mmHg.
> %% anki: 1798460768672 %%

> [!card]- What's the difference between zeroing and levelling an arterial line?
> Zeroing opens the transducer to air so atmospheric pressure reads 0. Levelling sets its height at the phlebostatic axis (4th intercostal space, mid-axillary line).
> %% anki: 1798460768771 %%

## Resonance and Damping
- The arterial waveform is a sum of sine waves at multiples of the heart rate
- **Natural frequency** is the frequency at which the system oscillates once disturbed. If it's close to the frequencies in the waveform the system resonates and exaggerates them, so it needs to be high (above about 24 Hz)
	- Short, stiff and wide tubing raises it
- **Damping** is the loss of energy that settles those oscillations. The best compromise is a damping ratio of about 0.64–0.7

![[arterial-line-damping.svg|The square wave test and the trace when optimally damped, over-damped and under-damped]] ^fig-arterial-line-damping

- **Square wave (fast flush) test:** open the flush valve, release it, and count the oscillations before the trace returns ([[#^fig-arterial-line-damping|Figure]])

| | Oscillations | Systolic | Diastolic | MAP | Look for |
| --- | --- | --- | --- | --- | --- |
| **Optimal** | 1–2 | True | True | True | |
| **Over-damped** | None, slurred | Falsely low | Falsely high | About right | Air bubble, clot, kink, soft tubing, flat pressure bag |
| **Under-damped** | More than 2 | Falsely high | Falsely low | About right | Long tubing, too many taps, tachycardia |

- MAP is the least affected by damping, so it's the number to titrate vasopressors to

> [!cloze]
> An over-damped arterial line reads systolic falsely ==low== and diastolic falsely ==high==, and the ==MAP== stays about right.
> %% cloze: 1 1 2 %%
> %% anki: 1798460768870 %%

> [!card]- How do you do a square wave test, and what does each result mean?
> Open and release the fast flush, then count the oscillations. 1–2 is optimal, none is over-damped, more than 2 is under-damped.
> ![[arterial-line-damping.svg|The square wave test]]
> %% anki: 1798460768972 %%

> [!card]- What makes an arterial line over-damped?
> Air bubble, clot at the catheter tip, a kink, soft tubing, or a flat pressure bag.
> %% anki: 1798460769071 %%

> [!card]- Why should the natural frequency of an arterial line system be high?
> So that it sits well above the frequencies in the arterial waveform. If they're close, the system resonates and exaggerates the systolic peak.
> %% anki: 1798460769176 %%

# Reducing Error
1. Level the transducer at the phlebostatic axis, and again whenever the bed or patient moves
2. Zero it to air
3. Check the pressure bag is at 300 mmHg, and the line is free of bubbles, clots and kinks
4. Do a square wave test
5. If the number doesn't fit the patient, check it against a cuff
# The Waveform
## Normal

![[arterial-waveform.svg|The radial arterial pressure waveform]] ^fig-arterial-waveform

- **Systolic upstroke** (anacrotic limb): LV ejection through the LVOT and aortic valve
- **Systolic peak:** not just LV contraction, since pressure waves reflected from the arterioles add to it. Hence it's low in very compliant vessels (e.g. neonates)
- **Dicrotic notch:** in a peripheral artery this comes mainly from reflected waves and peripheral resistance. The *incisura* is the sharp notch seen only in the aorta, and that one is aortic valve closure
	- A low notch suggests a low SVR
- **Diastolic run-off:** the elastic recoil of the aorta (Windkessel effect) stores about 40% of the stroke volume and keeps blood moving through diastole
- **MAP** is the area under the curve divided by the length of the cycle
- **Pulse pressure** is proportional to stroke volume divided by arterial compliance
	- Narrow in low output states: tamponade, cardiogenic shock, massive PE, tension pneumothorax
	- Wide in aortic regurgitation and vasodilation
- The upstroke follows the R wave by about 160–180 ms, which mostly matters for timing a balloon pump

> [!card]- What causes the dicrotic notch in a radial arterial trace?
> Mainly reflected waves and peripheral resistance. Aortic valve closure causes the incisura, which is only seen in the aorta.
> ![[arterial-waveform.svg|The radial arterial pressure waveform]]
> %% anki: 1798460769277 %%

> [!card]- What does a narrow pulse pressure suggest in a shocked patient?
> A low stroke volume: tamponade, cardiogenic shock, massive PE or tension pneumothorax.
> ![[arterial-pulse-pressure.svg|Narrow and wide pulse pressure, with normal dashed]]
> %% anki: 1798460769378 %%

## Moving Away from the Heart
- The systolic peak gets taller and narrower, the diastolic falls slightly, and the notch gets later and softer, because of reflected waves
- MAP barely changes, falling slightly
## Ageing and Hypertension
- Stiffer arteries can't stretch in systole, so the upstroke is steep. They also reflect waves sooner and store less, so systolic pressure and pulse pressure rise and the run-off is steeper
## Abnormal Waveforms

![[arterial-waveform-patterns.svg|Arterial waveform patterns against normal]] ^fig-arterial-waveform-patterns

- **Aortic stenosis:** slow, slurred upstroke with a low, late peak and narrow pulse pressure. The notch is often lost
- **Aortic regurgitation:** steep upstroke, then a rapid fall as blood runs back into the LV, so there's a wide pulse pressure and a low diastolic. It can also be bisferiens
- **HOCM:** bisferiens, with two systolic peaks. The first is ejection before the LVOT obstructs, the dip is the obstruction, and the second is what follows
- **Vasodilated shock:** wide pulse pressure with a low notch
- **Pulsus alternans:** alternate large and small beats with a regular rhythm, from severe LV dysfunction
- **Swing with the ventilator:** see [[Fluid Responsiveness#Pulse Pressure Variation]]

> [!card]- What does the arterial waveform look like in aortic stenosis?
> Slurred upstroke, low and late peak, narrow pulse pressure, notch often lost.
> ![[arterial-aortic-stenosis.svg|Aortic stenosis, with normal dashed]]
> %% anki: 1798460769478 %%

> [!card]- What are the two causes of a bisferiens arterial waveform?
> HOCM (LVOT obstruction in mid-systole) and aortic regurgitation.
> ![[arterial-bisferiens.svg|Bisferiens waveforms]]
> %% anki: 1798460769578 %%

> [!cloze]
> ![[arterial-pulsus-alternans.svg|A radial arterial trace]]
>
> Alternating large and small arterial beats with a regular rhythm is ==pulsus alternans==, and suggests severe ==LV dysfunction==.
> %% anki: 1798460769680 %%

# Sources
- [Normal Arterial Line Waveforms - Deranged Physiology](https://derangedphysiology.com/main/cicm-primary-exam/cardiovascular-system/Chapter-760/normal-arterial-line-waveforms)
- [Interpretation of Abnormal Arterial Line Waveforms - Deranged Physiology](https://derangedphysiology.com/main/cicm-primary-exam/cardiovascular-system/Chapter-761/interpretation-abnormal-arterial-line-waveforms)
- [Arterial Line Dynamic Response Testing - Deranged Physiology](https://derangedphysiology.com/main/cicm-primary-exam/cardiovascular-system/Chapter-759/arterial-line-dynamic-response-testing)
- [Resonance, Damping and Frequency Response - Deranged Physiology](https://derangedphysiology.com/main/cicm-primary-exam/cardiovascular-system/Chapter-734/resonance-damping-and-frequency-response)
- [Arterial Lines — ICU One Pager](https://onepagericu.com/a-lines)
- Youtube videos
	- [What is an A-line? Arterial line basics explained](https://www.youtube.com/watch?v=i8_5cepGguE)
	- [The Arterial Line Waveform EXPLAINED!](https://www.youtube.com/watch?v=UbwdbK2inZY)
	- [Common Changes in Arterial Line Waveforms](https://www.youtube.com/watch?v=R_d0FZRS4R0)
	- [The Arterial Line Setup REVIEWED!](https://www.youtube.com/watch?v=j0XruWjd_Zw)
