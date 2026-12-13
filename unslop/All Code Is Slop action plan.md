# All Code Is Slop (Except Mine) — Action Plan

Source: Lauren Tan (poteto), SpaceXSI, AI Engineer Code Summit 2026, 17:31. https://www.youtube.com/watch?v=O_zcc6Xl12g
Official talk page: https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine

**Thesis:** Don't trust agents blindly. Invest in the environment around them so you can trust the output. Claimed result: ~11,000 PRs in a month on the Grok Bot team, ~0.5% revert rate, performance stable or improving.

## Principle
Inverted trust pyramid, in order of where to spend effort:
1. Codebase (API design, architecture, lint rules, types, compilers, tests): deterministic
2. Verification (runtime and formal): checks the agent understood your intent
3. Prose (rules, skills, agents.md): judgment only, the thinnest layer

## Action steps

1. **Turn every agent correction into a code change, not a prompt change.** Before adding a line to rules or agents.md, ask: can this be a lint rule, type, or API redesign? (~3:00, 9:10)
2. **Clean the codebase first.** Agents copy whatever patterns exist, including workarounds and deprecated code. (Example from the talk: a timer workaround spread to 183 timers in the Cursor app.) (~4:30)
3. **Ban nuanced footguns in product code.** Example: ban React `useEffect` outside a few framework APIs. (~5:30)
4. **Encode architecture in directory structure + import bans.** Example: separate `electron renderer` and `electron main` top-level dirs, cross-imports blocked by a dependency-graph analyzer and lint. (~6:10)
5. **Ban most code comments** (~99%). They go stale, aren't enforceable, and agents use them to justify shortcuts. (~7:00–8:50)
6. **Write lint rules whose error messages tell the agent to fix the root cause**, not patch around it. (~9:00)
7. **Give agents runtime verification.** Let them run the app and use debugging tools (e.g. Chrome DevTools Protocol). Shift your review to artifacts: videos, screenshots, diagrams. (~9:40)
8. **Create a "feature map"**: a site map of app features from the user's viewpoint, so agents and you share vocabulary. (~10:20)
9. **Wrap drivers in reusable custom CLIs inside skills.** Cuts tokens and is testable. (~10:40)
10. **Layer in formal verification and property-based testing, experimentally.** TLA+ for model-checking cross-device notification flows, Lean for proving a virtualization library's algorithm, Bombadil for UI property testing. One more layer, not a silver bullet. (~10:50–11:50)
11. **Spend most tokens on verification** (she cites ~70% from Cindy Sridharan's experience, and says hers is similar). (~12:00)
12. **Visualize state machines** from the user's point of view using the statechart skill in her pstack plugin; review alongside videos and screenshots. Source: https://github.com/cursor/plugins/tree/main/pstack (~13:00)
13. **Only then automate the outer loop.** Automating a sloppy inner loop just produces more slop. Example: on each release, a cloud agent project fuzzes the app like a real user, opens fix PRs, and automerges. (~15:10–16:50)

## Suggested order to start
1. Pick your top 3 repeated agent mistakes → turn each into a lint rule with a helpful error message.
2. Add import-boundary rules matching your architecture.
3. Give agents a way to run and screenshot the app; write a feature map.
4. Remove stale comments and anti-patterns.
5. Add property-based / formal checks for your riskiest flows.
6. Add automated review/fuzz/fix loops last.

## Caveats (from the comment section, worth weighing)
- PR count is a weak metric (compare: lines of code); many commenters question what 11,000 PRs means.
- A top comment says the high velocity partly comes from agents reviewing code, filing issues, and fixing them in further PRs (~16:30), which can generate endless nitpick churn.
- Open question raised repeatedly: how do humans keep a mental model of the system at this volume?
- The speaker says it took her ~6 months to reach this setup.

## Corrections vs. auto-captions
"Graphbot" is **Grok Bot**. Dune, Bombadil, TLA+, Lean and pstack are spelled as above.
