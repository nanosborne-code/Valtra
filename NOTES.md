# Prototype notes

Design notes and parked ideas for the Operator Day prototype (Smart Key Welcome + Location Action Pins).

## Dark and light mode (parked idea, not built)

**Status:** idea only. Build it after the current test round, as a separate step. Agree with Jessie first, because her map and cards would get a night version too.

### Why it matters
- Most in-cab terminals have a **day mode and a night mode**. Many switch automatically with a light sensor or when the work lights come on. Dark screens reduce glare and reflections in the cab glass at night. Lighter, high-contrast screens are easier to read in direct sun.
- **Finland makes this a real need.** Operators work through long winter darkness, then midnight sun and glare off snow. Our 06:02 start-of-day scenario could be pitch dark or full daylight, depending on the month.
- It fits the **Smart Key** concept. The loading screen already lists personal settings that follow the operator (seat and mirrors, display layout, language). Screen mode belongs on that list.

### Research question
**Who should decide the screen mode: the tractor (automatic, by outside light) or the operator's key (personal preference)?**
This is the same trust-and-control question as the routines: what the tractor does for you, and when you stay in charge.

### Proposed design
1. **Loading screen row:**
   - Aino: "Display · Night mode (your setting)"
   - Eero: "Display · Auto (follows outside light)"
2. **The welcome brief explains the choice in one line**, for example: "It's still dark out, so I've switched to night mode."
3. **A one-tap sun/moon toggle in the top bar.** Watch whether participants notice it, use it, and expect the change to be saved to their key.
4. **A moderator switch in Prototype settings: outside light "Dark morning" / "Bright snow".** It changes what the assistant says and what Auto picks, not the participant's task.
5. **Ask-after questions:**
   - "Who should decide the screen mode, you or the tractor?"
   - "Should it follow you to another tractor?"

### What to avoid
- **Don't run some participants in dark mode and others in light.** If sessions differ, we can't tell why. Test the behaviour (personal vs. automatic), not the look.
- **Pick one look as the starting point** and keep it the same for every session.

### Cost
- The whole in-cab screen needs a consistent night version: brief, plan, map, routine cards, modals.
- To keep it small and consistent, reuse the colours of the existing dark screens (tap-in, loading, done).

### Current state (for reference)
- **The in-cab screen is mixed:** dark tap-in, loading, error and done screens and top bar; light brief, plan, map and cards. That reads as a day mode with dark system screens.
- **The page around the cab** already follows the computer's dark mode. This doesn't change the in-cab screen.
