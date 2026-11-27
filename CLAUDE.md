# Nexus: relationship-intelligence system (Buildr capstone)

- The plan: `BUILD-PLAN.md`. Always work on the first unticked step only.
- The design: `docs/architecture.md` (v2.2). If the plan and the design disagree, the design wins; note it in the plan's Progress log.
- Requirements: `docs/client/` (client brief + Buildr handbook).
- I am learning: explain every file you create in plain language, and which concept it shows.
- One step at a time. Run the step's "Done when" check, tick the box, add a Progress log line, then stop and wait for me.
- Never commit secrets. All model calls go through `src/nexus/gateway.py` (from step B5).
- Standards: industry + Anthropic best practice (see "Engineering standards" in BUILD-PLAN.md).
