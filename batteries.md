# Batteries

Robot batteries are expensive, non-standardized, hard to ship, and harder to replace. This list tracks what each robot uses, where to get spares, and practical notes from operators who've dealt with the logistics.

> **Why this exists (Mike, verbatim):** *"The humanoid batteries aren't swappable with the dog batteries, and I'm sure that each manufacturer has its own battery. So where do you get batteries when you need them? And batteries are super hard to ship. You end up with your robot without batteries where you can't do much."*

## Per-Robot Battery Specs

| Robot | Manufacturer | Battery Model | Voltage | Capacity | Chemistry | Swappable | Spare Price | Where to Buy | Notes |
|---|---|---|---|---|---|---|---|---|---|
| G1 | Unitree | Unitree G1 Pack | TBD | TBD | Li-Ion | Yes | TBD | Unitree direct, distributor | |
| Go2 | Unitree | Unitree Go2 Pack | TBD | TBD | Li-Ion | Yes | TBD | Unitree direct, distributor | Different from G1 pack |
| B2 | Unitree | Unitree B2 Pack | TBD | TBD | Li-Ion | Yes | TBD | Unitree direct | Different from Go2 pack |
| H1 | Unitree | Unitree H1 Pack | TBD | TBD | Li-Ion | Yes | TBD | Unitree direct | |
| K1 | Galbot | Contact Galbot | TBD | TBD | TBD | TBD | Contact Galbot | Galbot | |
| GR-1 | Fourier | Contact Fourier | TBD | TBD | TBD | TBD | Contact Fourier | Fourier | |
| Go1 | Unitree | Unitree Go1 Pack | TBD | TBD | Li-Ion | Yes | TBD | Unitree direct | Previous-gen dog |

## Third-Party & Universal Batteries

| Product | Voltage | Capacity | Chemistry | Compatible With | Buy Link | Price (USD) | Notes |
|---|---|---|---|---|---|---|---|
| TBD | — | — | — | — | — | — | Community contributions needed here |

## Shipping Batteries: What You Need to Know

- **Air freight is restricted.** Batteries above 100 Wh generally cannot fly on commercial aircraft. Most humanoid and quadruped batteries exceed this threshold.
- **Sea freight works but is slow.** If you're ordering a robot with batteries, they'll come by sea — plan for 4–8 weeks.
- **Courier services (DHL, FedEx) have hazmat procedures.** They can ship batteries, but it costs extra and requires paperwork. Some vendors won't do it.
- **The "borrow a battery" pattern.** As Nils noted: when a robot startup travels without batteries (because they can't fly with them), they borrow from a local operator. A community-maintained list of who has spare batteries in which city could be useful. See [Battery Sharing](#battery-sharing) below.

## Battery Sharing (Couch Surfing for Robots)

Nils: *"I just had the fun experience of lending my batteries to another robotic startup because they were traveling to Hong Kong and couldn't bring the batteries."*

If you have spare batteries and are willing to lend/rent them to traveling robot operators in your city, add yourself here:

| Location | Contact | Robots Covered | Batteries Available | Terms |
|---|---|---|---|---|
| TBD | — | — | — | — |

> This is an experiment. If it gets traction, we'll formalize it. If it gets weird, we'll remove it.

## Chargers

| Robot | Charger Model | Input | Charge Time | Spare Price | Where to Buy | Notes |
|---|---|---|---|---|---|---|
| Unitree Go2 | Unitree Go2 Charger | TBD | ~2 hrs | TBD | Unitree direct | Different from G1 charger |
| Unitree G1 | Unitree G1 Charger | TBD | ~2 hrs | TBD | Unitree direct | |

## Adding to This List

1. Fork this repo
2. Add a row to the relevant table
3. If you know the battery model number, voltage, capacity, or chemistry — add it. If not, `TBD`.
4. If you've shipped batteries internationally, add your experience to the shipping notes.
5. If you have spare batteries to share, add yourself to the sharing table.
6. Open a PR.

**Safety note:** Never guess battery specs. Only add information you can verify from the manufacturer's documentation or your own direct experience.
