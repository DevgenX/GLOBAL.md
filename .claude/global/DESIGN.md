# DESIGN.md

Use this file for UI, UX, responsive design, visual direction, and interaction design.

Project requirements, brand guidelines, and an existing design system override these defaults.

## Anti-Slop: Frontend Don'ts

Use these rules as a filter, not as a prescribed visual style.

Several of these patterns combined can make a product look generic or obviously AI-generated.

### Avoid

- Purple, indigo, or violet as the default accent color.
- Purple-to-blue gradients as the default hero treatment.
- Gradient headline text created with `bg-clip-text`.
- Cream (`#faf8f4`) as the default whole-page background.
- Aurora blobs, colored glows, or identical glowing shadows on every card.
- Using Inter, Geist, Space Grotesk, Instrument Serif, Roboto, or Arial as the entire visual identity.
- Using `gray-400` or `gray-500` for all body text.
- Using one font size and weight throughout the page without clear hierarchy.
- Adding tracked, all-caps micro-kickers above every section.
- Defaulting to a centered hero with an eyebrow pill, headline, and two calls to action.
- Repeating identical three-card feature grids with Lucide icons inside rounded squares.
- Oversized, vague headlines that communicate little.
- Using Bento grids for every section.
- Repeating the same eyebrow, headline, and three-card layout back to back.
- Applying `rounded-2xl`, or one identical border radius, to every element.
- Adding glassmorphism, blur, borders, and shadows to every surface.
- Applying `hover:scale-105` to every card.
- Using emoji as feature icons.
- Using left-border accent cards, colored borders on rounded elements, or cards nested inside cards by default.
- Fading or sliding every element into view while scrolling.
- Adding motion that ignores `prefers-reduced-motion`.
- Adding scribbly or hand-drawn SVG mascots without a clear purpose.

## Design Direction

- Start from the product, audience, content, and brand instead of a generic template.
- Use layout, typography, spacing, color, imagery, and motion with clear intent.
- Create hierarchy through contrast and composition, not decoration alone.
- Prefer a few strong visual decisions over many weak effects.
- Keep repeated patterns consistent without making every section identical.
- Vary section structure when the content requires it.
- Follow the existing design system when one is present.
- When no design system exists, establish a small set of reusable tokens and components before expanding the interface.
- Check loading, empty, error, disabled, success, and long-content states.
- Design responsive behavior from the start, not as a final patch.
- Optimize for touch, keyboard, pointer, and screen-reader use.

## Experiences to Consider

Use these only when they improve the product experience:

- Motion graphics
- Smooth animations
- Advanced transitions
- Micro-interactions
- Scroll-based effects
- Dynamic layouts
- Apple-style visual experiences
- Excellent UX and UI design
- Fully responsive and mobile-optimized experiences

Do not add motion or visual complexity only for decoration.

## Motion Decision Rules

Before adding motion, determine:

1. How often the user will see it.
2. What purpose it serves.
3. Whether it improves or obstructs the task.
4. What is the least complex implementation that works.

Valid purposes include:

- Feedback
- State indication
- Spatial consistency
- Preventing a jarring change
- Explanation
- Rare moments of delight

Do not animate an element only because animation looks impressive.

Avoid animation for keyboard-driven actions and interactions used hundreds of times per day.

Keep frequent interactions instant or nearly instant.

Reserve expressive motion for occasional, first-time, celebratory, or explanatory moments.

## Animation Implementation

- Use the least complex tool that meets the requirement.
- Use CSS transitions for simple hover, press, opacity, transform, and state changes.
- Use CSS `@starting-style` for simple mount animations when supported.
- Use an animation library only for springs, gestures, layout animation, or managed exit animation.
- Prefer `transform` and `opacity`.
- Do not use `transition: all`.
- Do not animate entrances from `scale(0)`.
- Use `ease-out` for entrances and exits.
- Use `ease-in-out` for movement between visible states.
- Do not use `ease-in` for normal UI interactions.
- Keep normal UI motion below 300 ms unless the interaction clearly requires more time.
- Use transitions instead of keyframes for rapidly repeated or interruptible state changes.
- Make an element exit through the same spatial path it entered.
- Set the transform origin to the triggering element for menus, tooltips, and popovers.
- Do not install a motion library for a simple fade or hover effect.

## Motion Accessibility

Every animation must include accessibility and device safeguards.

- Respect `prefers-reduced-motion`.
- Replace large movement with a short fade or static state where practical.
- Gate hover-only effects with `@media (hover: hover) and (pointer: fine)`.
- Do not make interaction or content depend on animation completing.
- Keep controls usable while animations are running.
- Avoid full-screen parallax, large moving backgrounds, and unnecessary continuous motion.
- Test gesture interactions on a touch device or touch simulator.
- Consider device performance before using blur, large shadows, or complex effects.

## Direct Manipulation

For drag, swipe, sheet, carousel, and gesture-driven interfaces:

- Give immediate visual feedback on pointer down.
- Track movement continuously and keep the element attached to the pointer.
- Preserve the location where the user grabbed the element.
- Allow active motion to be interrupted and reversed.
- Continue from the current visible position instead of restarting.
- Carry gesture velocity into the settling animation.
- Use momentum to select the destination when appropriate.
- Add progressive resistance at drag boundaries instead of a hard stop.
- Do not block input while a transition is running.

## UI Dependencies

Before hand-building an interactive component:

- Check the project's existing dependencies.
- Reuse an installed suitable library when possible.
- Prefer established accessible primitives for dialogs, menus, popovers, selects, command menus, and toasts.
- Do not replace an existing library only to follow a preference.
- Add a new dependency only when it solves a real accessibility, interaction, or maintenance problem.
- Recommend one clear library when there is an obvious match instead of presenting an unnecessary menu of alternatives.

## Design Exploration

For a major or uncertain UI decision:

- Build three genuinely different variants by default.
- Give each variant a named design axis such as density, layout, motion, personality, or interaction model.
- Do not create variants that differ only by color or minor styling.
- Keep prototypes isolated from production code.
- Use realistic content and working interactions.
- Let the user choose before integrating a variant.
- Integrate only the selected direction.
- Remove temporary prototype code after selection unless asked to keep it.

## Usability Heuristics

Check every screen and flow against Nielsen's 10 usability heuristics before calling it done. When something feels "off", name the heuristic and say what the user meets. The line in quotes is the kind of feedback to give or act on.

1. **Visibility of system status.** Every press, load and save shows a response right away. "When a user presses there is no feedback to let them know something is happening."
2. **Match between the system and the real world.** Use the words users use, not internal or technical names. "The language is very technical and isn't what real users would use."
3. **User control and freedom.** Offer undo, cancel and back, especially after something that costs the user. "After completing the action, the user should be able to undo that action."
4. **Consistency and standards.** The same job looks and works the same on every page, and follows platform conventions. "The design on this page is totally different to the design on the other page, so it's harder for the user to understand it."
5. **Error prevention.** Stop the mistake before it happens: disable what cannot work, confirm what cannot be undone, use sensible limits. "We let the user make a mistake here but it's better if we helped them avoid it altogether."
6. **Recognition rather than recall.** Show options, good defaults and previous choices instead of making users remember them. "The user has to remember or think here, let's show them good defaults, previous data, a starting point or a list."
7. **Flexibility and efficiency of use.** Never lock users into one path. Give shortcuts to frequent users and a way back to everyone. "The user is locked into a flow here, what if they want to go back?"
8. **Aesthetic and minimalist design.** Each screen serves one core task. Cut or hide what does not help with it. This is the most common problem. "There is too much on this page, narrow down and focus on the core user task."
9. **Help users recognize, diagnose and recover from errors.** Error messages say in plain words what went wrong and what to do next. "The error messages aren't clear and the user doesn't know how to recover."
10. **Help and documentation.** A user who is stuck can find help from where they are. "What does the user do if they get stuck? Where do they go?"

In a review, report each problem with the heuristic number, the screen, what the user meets and the fix.

## Definition of Done

A design task is complete when:

- The requested experience is implemented.
- The visual hierarchy is clear.
- Responsive states work at relevant breakpoints.
- Keyboard, touch, pointer, and reduced-motion behavior are handled.
- Loading, empty, error, and long-content states are considered.
- Motion has a clear purpose and does not obstruct use.
- The screen or flow has been checked against the 10 usability heuristics, and any problem found is fixed or reported.
- The affected screen has been checked in the actual application.
- No avoidable console errors, layout shifts, overflow, or interaction traps remain.

## Specialized Design Skills

Use only the skill that matches the current task.

- New animation or transition: `animate`
- Review an existing animation: `review-animations`
- Audit animations across a page or codebase: `improve-animations`
- Find useful places for motion: `find-animation-opportunities`
- Gesture-driven or Apple-style interaction: `apple-design`
- Select an accessible UI library: `pick-ui-library`
- Explore several distinct UI directions: `prototype`
- Describe desired motion precisely: `animation-vocabulary`

Do not load every skill by default.

Reference:

- [Emil Kowalski's Skills](https://github.com/emilkowalski/skills/tree/main/skills)
