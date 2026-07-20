<!-- TEMPLATE — copy to .github/PULL_REQUEST_TEMPLATE.md in each
     project repo. Use it when collaborating; for solo low-stakes
     work a mental pass through this list before merging is enough. -->

## Summary

<!-- What and why, 2-4 sentences. Conclusion first. -->

## Spec

- OpenSpec change: `openspec/changes/<name>/` <!-- or: "Trivial
  change / spike, no spec — <reason>" -->

## AI assistance

<!-- Disclosure, not confession — tells a reviewer (or future-you)
     where to probe. -->
- Substantial AI-generated code: yes/no. If yes: tool + model.
- I can explain every line of this diff and I own it.

## Review checklist (self-check, or reviewer's if collaborating)

- [ ] Firmware/hardware-adjacent change: double-checked timing,
      power, or interface assumptions — or N/A
- [ ] Safety-relevant actuation: defaults to confirming, not
      guessing, on uncertain input — or N/A
- [ ] Network-exposed code (IoT/domotics/agent): no hardcoded
      credentials, no open unauthenticated endpoints — or N/A
- [ ] No new dependencies — or `approved-dependencies.txt` updated
      in this PR with a one-line reason
- [ ] Off-stack technology: none — or a short ADR written down

## Documentation

Documented: <!-- what changed in this project's own README/docs, or
"No doc impact — <reason>" -->

## Learnings

Learnings: <!-- link to a context/learnings/ file, link to the
context-fix commit, or "none" — but state it explicitly. -->
