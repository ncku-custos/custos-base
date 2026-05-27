# CLAUDE.md — custos-base

The foundation repo of the Custos drone stack, and the home of **how we work**. This file is **principles, not state** — what exists and what's broken lives in code, issues, and notes, so this stays evergreen instead of rotting the way a status-tracking doc does.

## Where this came from

Custos began as a 9-repo polyrepo with 13 ADRs, cross-repo CI dispatch, and full release tooling — and zero features. The machinery outweighed the substance, and the reading load alone became the reason nothing got built. So we reset: one clean org (`ncku-custos`), one repo to start, and a philosophy built around a solo, time-constrained, learning-first developer. The old scaffold is archived at `NCKU-custos-old` for reference, not reuse.

## Philosophy

- **Learning-first, build-as-learning.** The bottleneck is time and reading load, not typing. Optimize for being able to *start and learn*, not for enterprise completeness.
- **Minimize pain-to-change.** Make change cheap by default. Only a short list of things are genuine one-way doors (below) — get those right, keep everything else cheap and reversible.
- **Minimize blast radius.** Keep changes local. Fewer boundaries = smaller blast radius. The smallest blast radius for a cross-cutting change is one atomic commit in one repo — which is why we start as one repo.
- **Build nothing until needed.** Decide the *constraint* now; defer the *artifact* until something real needs it. No speculative machinery.
- **Start minimal, extract lazily.** Capabilities and features begin as packages here. A package earns its own repo only when it has an independent release cadence, separate visibility, or heavy optional dependencies — not before.
- **Right-size process to a team of one.** Cross-repo CI, per-team CODEOWNERS, multi-repo release tooling are big-team strategies; for one person they're pure tax. Concentrate discipline only where breakage is expensive: the flight-critical base and the one-way doors.
- **Resist the second system.** v1 over-engineered. The temptation now is to apply every lesson at once and over-engineer differently. Less-but-current beats more-but-comprehensive.

## The one-way doors (get these right; defer everything else)

Expensive or impossible to reverse — worth care from commit 1:

1. **Public history is permanent.** No secrets, ever. No per-drone identity/calibration data in git.
2. **License** — Apache-2.0; changing it later needs every contributor's consent.
3. **LFS before the binary** — declare the pattern in `.gitattributes` *before* committing a matching file.
4. **NOVATEK isolation** — the closed SDK wrapper stays a separate **private** repo. Public code depends only on the message interfaces, never the wrapper.

Not one-way doors yet (cheap now — don't agonize): naming, repo granularity, interface field layout, ROS distro. They only harden once external dependents exist.

## Development cycle

1. **Pick the smallest thing actually needed now** — a real need, not a speculative one.
2. **Check the one-way doors.** Touches one? Get it right. Otherwise keep it local and cheap.
3. **Build it minimal**, as a package here.
4. **Run it and learn.** Let reality grade the design — real code reveals wrong boundaries better than any diagram.
5. **Capture the learning** — rough notes in the workshop (Obsidian), distilled into README/docs only once stable. Don't pour raw notes into the repo; that rebuilds the reading wall.
6. **Act on pain, not prophecy.** When a boundary *repeatedly* hurts, fix it then: extract a package to its own repo, or split one that grew two jobs. A feature that keeps cutting across everything is a signal about the seams, not a failure.

## Heuristics for any decision

- "If I deleted this, what breaks or gets re-litigated expensively?" Nothing → don't add it.
- Tier by *what can vary independently*, not by how-often-used or by discipline.
- Prefer a package in one repo over a new repo. Reserve new repos for what has earned independence.
- Uncertain? Keep the option open (cheap to change) over committing early.

## Architecture orientation (current direction — will evolve)

- **Companion-computer-centric.** Logic runs on the companion computer; the flight controller is commanded over the link only when flight actuation is needed. Payload/effectors (speaker, net, servos) are companion-side, never through the FC — this keeps the flight-critical path small and guarded.
- **One companion base + specialised features.** `custos-base` is the always-present foundation (bringup, shared configs, interfaces, essentials). Features are optional, toggleable, and depend *downward* on the base — never the reverse. That direction is the stability/safety firewall: an experimental feature must not be able to destabilize flight.
- Detail beyond this is deferred until a feature needs it.

## How to work here

- **Challenge over-agreement.** Push back on over-engineering and speculative complexity; attack plans on their pain-to-change points. Real critique beats polite assent.
- **Keep this lean.** If this file starts accumulating state or ceremony, it's drifting from its purpose — cut it back.
- *Planned aid (not yet — there's only one place to look): use agents to scope a feature, reporting what to touch and gathering cross-repo context, once the stack spans more than one repo.*
