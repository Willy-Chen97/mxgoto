# MXgoto

A rocket design game that fits in a single HTML file. Pick a propellant, bolt on engines, decide how many stages you can afford, then light it and find out whether the thing actually reaches orbit.

Open `MXgoto.html` in Chrome or Edge. No build step, no server, no install.

---

## Why it exists

Most rocket calculators answer one question: what is the specific impulse. That number is easy to look up and hard to feel. So the interesting part got moved into the loop instead — every launch rolls for failures, and every failure leaves a report you have to read before you can fix it.

You end up learning the trade by losing. The hydrogen upper stage gives you the best exhaust velocity and then fails to lift off because hydrogen is bulky and the first stage can't push. The cheap solid booster saves money right up until the separation mechanism jams. Six redundant systems get you to orbit with a heavier, more expensive rocket than the guy next to you.

## What's in it

Four views along the top, all on one page.

**Design bench** — mission, real rocket presets, configuration, subsystems. Eight real vehicles (Falcon 9, Falcon Heavy, Starship, Saturn V, Long March 5, Long March 2F, Soyuz, Electron) load as starting points, complete with their paint scheme. Load one, then change whatever you want.

**Launch pad** — a live drawing of your rocket that redraws on every edit, five scoring dimensions with a radar plot, and the ignition button. The only primary button in the app.

**Comparison board** — vacuum specific impulse, chamber temperature and exhaust molar mass for all five propellants, plotted from the same dataset the simulation uses.

**Post-flight report** — the flight timeline with incidents marked, the review, the list of accidents this particular design cannot survive, the cost breakdown, and your last eight flights.

## How the numbers are made

Propellant performance is computed, not copied. `scripts/compute_propellants.py` runs Cantera through a stepped equilibrium expansion: equilibrium composition and adiabatic flame temperature at 10 MPa, then forty isentropic steps down to a 5 kPa vacuum exit, re-solving equilibrium at each step. Sea level and vacuum share the same expansion path and are cut at different pressures.

Peak vacuum Isp and the mixture ratio it occurs at:

| Propellant | Isp (s) | O/F | Tc (K) | Exhaust M (g/mol) |
| --- | --- | --- | --- | --- |
| LH2 / LOX | 470.4 | 4.75 | 3355 | 11.3 |
| CH4 / LOX | 383.7 | 3.63 | 3673 | 22.1 |
| RP-1 / LOX | 375.3 | 3.00 | 3800 | 23.9 |

Hydrogen wins because its exhaust weighs less than half of kerosene's, and exhaust velocity goes as the square root of temperature over molar mass. That is the whole trick, and it is the third curve on the comparison board.

Solids and hydrazine use published figures instead. Both are non-equilibrium systems with metal additives, and running them through the same equilibrium assumption gives worse answers than the literature does.

Flight simulation is one-dimensional and runs at 0.5 s steps: sea level atmosphere for the first 160 s, vacuum after that, boosters burning in parallel and dropping when they run dry, and 15% of the first stage propellant set aside if you ticked recovery.

## Failures and redundancy

Ten incidents, each with a probability and a countermeasure — either a subsystem you can buy or a configuration that already covers it.

Ignition cutoff is survivable if the first stage has five or more engines, because the remaining ones still have enough thrust. Separation failure needs redundant bolts. Guidance drift needs a second IMU. Reentry burn-through needs thermal protection, which is dead weight on every flight that doesn't come back.

Each subsystem costs mass and money. Mass eats payload. A fully redundant rocket typically loses one or two tonnes of payload against the same design stripped bare, and that is the price of the accidents you don't have.

If the countermeasure is present, the incident is logged as handled and the flight continues. If it isn't, the flight ends there — the timeline stops at that second and nothing after it happens.

## Scoring and cost

Five dimensions, twenty points each: overall design (delta-v margin, thrust-to-weight, payload fraction, economics), structures (mass fraction, fineness ratio, stage count), propulsion (Isp, thrust density, propellant pairing), guidance and recovery, and subsystem coverage. Total converts to S through D.

Cost is quoted per kilogram of payload, not per launch. Total vehicle cost divided by payload mass. Launch price tells you how big the rocket is; cost per kilogram tells you whether the design is any good. Propellant prices are stored per tonne and converted to per kilogram on screen for the same reason.

## Files

```
MXgoto.html                   the whole app, CSS and JS inline, data already baked in
data/propellants.json         Cantera output, including the assumptions list
data/validation_plot.png      Isp / temperature / molar mass sanity plots
data/compute_log.txt          what the solver did, in order
scripts/compute_propellants.py
README.md
AI使用说明.md                  how AI was used in this project (Chinese)
演示视频脚本.md                90 second demo script (Chinese)
```

To regenerate the data: `python scripts/compute_propellants.py`, then paste the JSON into the `/*__DATA__*/` placeholder in the HTML. The current build already has it inlined, so day-to-day edits don't need this.

## Known limits

Worth reading before you judge the numbers.

**It's one HTML file, not a React app.** A judge double-clicks and it runs. That constraint won, and the file is now around 1700 lines; the next feature should probably be the one that forces a split.

**It isn't a six-degree-of-freedom trajectory.** There is no angle of attack, no aerodynamic heating, no closed-loop guidance. It answers "does this design have the energy and the engineering sense to work", not "would this thing fly".

**Incidents are dice rolls inside time windows, not a fault tree.** Probabilities are order-of-magnitude figures from public accident statistics. They exist to create pressure on your decisions and are useless for reliability analysis.

**Engine thrust and price figures are public approximations.** Real prices are commercial secrets and the public numbers contradict each other.

**Saturn V's actual thrust-to-weight is 1.18.** That's why the minimum for a clean liftoff is set at 1.15 instead of the usual 1.2. It isn't a relaxed standard, it's history refusing to sit below the line.

**The data note in the app lists every simplification.** It comes from `meta.caveats` in the JSON and is readable in the UI, not buried in code.

## Sources

`gri30` species set from Cantera for the equilibrium chemistry, with n-dodecane thermodynamics taken from the Reitz mechanism. Engine figures, vehicle masses and payload capacities from public sources: SpaceX, NASA, CNSA pages for Long March 5 and Long March 2F, the public Saturn V flight manual. The peak-Isp-on-the-rich-side result matches NASA CEA worked examples.
