Film Log helps with the darkroom side: development times, push and pull, the chemistry you've mixed, and developing several rolls at once.

> **The times are starting points.** They come from manufacturers' datasheets. Always check the datasheet that came with your film or kit.

**On this page:** 
[The development calculator](#the-development-calculator) · [Push and pull](#push-and-pull) · [Temperature](#temperature) · [Expired film](#expired-film) · [Chemical sets](#chemical-sets) · [Developing a batch](#developing-a-batch) · [Recording a roll you developed](#recording-a-roll-you-developed)

---

## The development calculator

**Develop tab → Development calculator.**

1. Choose the **process**: B&W, C-41, E-6 or ECN-2.
2. Choose the **film** and the **developer** or kit, and the **dilution** for B&W.
3. Set the ISO you **shot at** and the **temperature** of your developer.
4. The calculator gives the **developer time** and a **step-by-step list** of the whole process (developer, stop, fix, wash, wetting agent, or the steps of your colour kit).

It **warns in red** when something is risky: a temperature that can damage the film, a time under 5 minutes (hard to develop evenly), or a push or pull past what the datasheet covers, where the time is a guess.

From the result you can tap **Start a batch with these settings**, or save it to a roll.

"No recipe for this combination" means there's no datasheet time for that film in that developer yet. You can [help add one](https://github.com/Son9502/Film-Log/blob/main/CONTRIBUTING.md#recipes-and-other-reference-data).

## Push and pull

**Pushing** means shooting film at a higher ISO than the box says (400 film at 800) and developing it longer to make up for it. **Pulling** is the reverse. Each doubling of ISO is one stop.

You don't need to work it out: set the ISO you shot at when you load the roll, and the calculator uses the difference from box speed.

## Temperature

B&W developer is normally used at **20 °C (68 °F)**. Film Log adjusts the time between **18 °C and 26 °C (64–79 °F)**.

- **Colder:** development is slow and uneven.
- **Warmer:** the emulsion softens and can crack (reticulation).
- Keep the stop, fixer and wash within a few degrees of the developer.

Colour processes (C-41, E-6, ECN-2) run hot and need their temperature held closely. Follow your kit's instructions.

## Expired film

Old film loses sensitivity, so it's usually given **extra exposure**: about **one stop per decade** past expiry, less if it was kept cold, more for fast film. Film Log suggests the amount when you load expired film.

It's then **developed as normal, at box speed**, not pulled, because the extra exposure only makes up for its age.

## Chemical sets

A chemical set is a developer or kit you've mixed. Tracking it tells you when it's worn out or too old.

**Develop tab → + New chemical set.** Enter:
- the developer or kit, and the dilution;
- the **date mixed**, the **volume** and the **working solution**;
- its **shelf life (days)** and **capacity (rolls)** from the datasheet;
- any rolls it has already developed.

Each set's card shows how many rolls it has developed. Use **+ roll** and **− roll** to correct the count by hand; developing a batch counts its rolls for you.

## Developing a batch

A batch is several rolls developed together in one tank.

1. **Develop tab → Start a batch** (or from the calculator's result).
2. Choose the **chemical set**.
3. Pick the **rolls to develop** from those waiting (To Develop or In Development).
4. Film Log gives the **time for each roll** and checks they can share a tank.
5. Develop, then enter the **temperature** and **time used**, and tap **Finish batch → In Scanning**. Every roll in the batch moves on together.

**Why won't a batch take some rolls?** Every roll in a tank needs:
- the **same process** (all C-41, for example);
- the **same rem-jet handling** (motion picture film with a rem-jet backing can't share a tank with film without one);
- development **times within 5%** of each other.

Rolls whose film has **no recipe** can't be timed, so they can't join. A film whose process isn't set needs it set first, in Settings → My Gear.

## Recording a roll you developed

Developed a single roll outside a batch? Open it and tap **Scan myself**. Film Log asks **how you developed it** (developer, dilution, time, temperature, and fixer and wetting agent if you like) and keeps that with the roll. The roll moves to **In Scanning**.

---

[← Back to Home](Home) · Previous: [Scans and importing](Scans-and-importing)
