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

## Definition of Done

A design task is complete when:

- The requested experience is implemented.
- The visual hierarchy is clear.
- Responsive states work at relevant breakpoints.
- Keyboard, touch, pointer, and reduced-motion behavior are handled.
- Loading, empty, error, and long-content states are considered.
- Motion has a clear purpose and does not obstruct use.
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
