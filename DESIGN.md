# DESIGN.md

## Anti-Slop: Frontend Don'ts

Use this guide as a filter when designing a UI or page.

It does not prescribe a specific visual style.

Several of the patterns below, when combined, can make a product look generic or obviously AI-generated.

These rules are defaults, not overrides.

Follow the user's requirements, the product's brand, and the existing design system when they provide more specific direction.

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

## Use When Designing

Consider the following when they improve the product experience:

- Motion graphics
- Smooth animations
- Advanced transitions
- Micro-interactions
- Scroll-based effects
- Dynamic layouts
- Apple-style visual experiences
- Excellent UX and UI design
- Fully responsive and mobile-optimized experiences

Use motion and visual complexity only when they improve clarity, feedback, orientation, usability, or comprehension.

Respect accessibility requirements, `prefers-reduced-motion`, device performance, and touch interaction.

## Design Direction

- Start from the product, audience, content, and brand instead of a generic landing-page template.
- Use layout, typography, spacing, color, imagery, and motion with clear intent.
- Create hierarchy through contrast and composition, not decoration alone.
- Vary section structures when the content requires it.
- Prefer a few strong visual decisions over many weak effects.
- Keep repeated patterns consistent without making every section identical.
- Use animation only when it improves feedback, orientation, or comprehension.
- Check responsive behavior, accessibility, loading states, empty states, and error states.
- Follow the existing design system when one is present.
- When no design system exists, establish a small and coherent set of reusable tokens and components before expanding the interface.

## Design Skills

Use the relevant design and animation skills from the following repository:

- [Emil Kowalski's Skills](https://github.com/emilkowalski/skills/tree/main/skills)
