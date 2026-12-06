---
date: 2026-12-06
---
# States
- The voltage-gated Na⁺ channel carries two gates in series, so it has three states rather than two
	- **Activation gate:** shut at rest, opens within a fraction of a millisecond when the membrane depolarises
	- **Inactivation gate:** open at rest, swings shut about a millisecond after the channel opens
- Hence the cycle runs resting → open → inactivated → resting, and only in that direction
	- **Resting:** activation gate shut, inactivation gate open, so the channel is shut but *available*
	- **Open:** both gates clear, so Na⁺ enters down its electrochemical gradient and depolarises the membrane
	- **Inactivated:** activation gate open, inactivation gate shut, so the channel is shut and *unavailable*, however strong the stimulus
- Recovery from inactivation requires the membrane to repolarise
- This is the asymmetry the rest of the note turns on: depolarisation both opens the channel and, if it persists, stops it reopening

![[sodium-channel-states.svg|The three states of the voltage-gated sodium channel. Depolarisation opens the channel, which then inactivates itself within a millisecond; only repolarisation returns it to the resting state. A membrane held depolarised therefore has no available channels and cannot conduct]] ^fig-na-states

> [!card]- Why does the voltage-gated Na⁺ channel have three states rather than two?
> It has two gates in series. The activation gate is shut at rest and opens on depolarisation; the inactivation gate is open at rest and shuts a millisecond later. So the channel is shut in two different ways: resting (available) and inactivated (unavailable).

> [!cloze]
> Recovery from inactivation requires the membrane to ==repolarise==.

> [!card]- What distinguishes the resting state from the inactivated state, given that the channel is shut in both?
> Availability. A resting channel opens if the membrane depolarises; an inactivated channel does not, whatever the stimulus.

# Action potential
- Depolarisation to threshold opens enough channels that Na⁺ entry depolarises the membrane further, which opens more channels
- This regenerative positive feedback is why the [[Action Potential]] is all-or-none
- Inactivation terminates the upstroke; K⁺ efflux then repolarises the membrane
- The impulse propagates because local current from a depolarised segment brings the next segment to threshold

# Refractoriness
- **Absolute refractory period:** so many channels are inactivated that no stimulus will produce an action potential
- **Relative refractory period:** some channels have recovered, so a larger than normal stimulus will fire the membrane
- Refractoriness therefore sets the maximum firing frequency, and stops the impulse travelling backwards into membrane it has just crossed

> [!card]- What accounts for the absolute refractory period?
> Na⁺ channel inactivation. Until the membrane repolarises and the channels recover, there are too few available channels to generate a regenerative upstroke.

# Sustained depolarisation
- A membrane held depolarised never repolarises, so its channels inactivate and stay inactivated
- The membrane becomes electrically inexcitable, even though the stimulus continues: the block is downstream of the stimulus, not a failure of it
- This is the mechanism of the depolarising block produced by [[Neuromuscular Blocking Drugs#Suxamethonium|suxamethonium]] at the [[Neuromuscular Junction]], where the drug holds the end plate depolarised and the surrounding membrane cannot generate an action potential
- The same principle explains the weakness of severe hyperkalaemia, where a less negative resting potential leaves a proportion of channels inactivated before any stimulus arrives
- [[Local Anaesthetics]] exploit the same states, binding the channel preferentially when it's open or inactivated: [gap]

> [!card]- Why does a membrane that is held depolarised stop conducting?
> Its Na⁺ channels inactivate and cannot recover, because recovery requires repolarisation. The membrane is then inexcitable despite continued stimulation.

> [!cloze]
> A depolarising neuromuscular block works by holding the end plate depolarised, so the surrounding voltage-gated Na⁺ channels remain ==inactivated==.
