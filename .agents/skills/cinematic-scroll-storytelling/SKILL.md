---
name: cinematic-scroll-storytelling
description: Build premium editorial scroll experiences with restrained Lenis, GSAP ScrollTrigger, pinned scenes, horizontal storytelling, parallax and text reveals. Use when designing or refining scroll-led storytelling for BR WEB STUDIO.
---

# Cinematic Scroll Storytelling — BR WEB STUDIO

Based on the upstream Meng To skill: https://github.com/MengTo/Skills/tree/main/agent-skills/web-design/cinematic-scroll-storytelling

## Target experience
The page should unfold like a carefully directed editorial film. Scrolling is part of the storytelling, but the visitor must always feel in control. Motion should be smooth, deliberate, responsive and tied to the content's meaning.

## Existing project constraints
- The approved hero/opening is considered strong: preserve it unless asked otherwise.
- The user has explicitly said the previous smooth scroll felt too fast. Do not increase speed or impose aggressive scroll hijacking.
- Prefer native scrolling on touch devices. Mobile horizontal sections should support natural finger swipe.
- The experience rail may use horizontal scroll on desktop only when the story benefits from it; provide a direct, usable mobile fallback.
- Do not add sound or autoplay audio.
- Do not add a preloader unless it materially improves the experience and never delay access to content.

## Motion language
- Luxury editorial, precise, quiet and confident.
- Use GSAP + ScrollTrigger for purposeful reveals, pinned scenes, parallax and scroll-linked progression.
- Use Lenis only when it improves the actual experience. Keep the motion restrained; tune lerp and wheel multiplier conservatively and validate the perceived speed.
- Scrubbed scenes should use linear easing and a generous scroll distance so the user controls the pace.
- Use clip-path or masked text reveals selectively; preserve readable text and accessibility.
- Parallax distances should be small and never reduce readability.
- Avoid bounce, elastic motion, aggressive scale jumps, constant animation, excessive blur and simultaneous effects.
- Every animation must communicate hierarchy, transition, depth or progress. If it is only decorative, remove it.

## Implementation order
1. Make the static content and layout excellent first.
2. Define the scene sequence and what each scene communicates.
3. Add only the essential scroll-triggered reveals.
4. Add pinned or horizontal storytelling only where it creates a clear narrative benefit.
5. Add subtle parallax and text masking where appropriate.
6. Add reduced-motion, touch and small-screen fallbacks.
7. Refresh ScrollTrigger after images, fonts and layout changes.
8. Check for pin spacing, sticky overlap, scroll traps, overflow and performance.

## Mobile and accessibility
- Respect prefers-reduced-motion: no smooth-scroll layer, no pinned scenes that block reading, all content visible.
- Keep native touch scrolling. Do not hijack vertical swipe to force horizontal movement.
- Use swipeable horizontal rails with scroll-snap where suitable; make the next card visibly discoverable.
- Keep tap targets comfortable and prevent hover-only interactions.
- Avoid animations that cause dizziness or hide content before it enters view.

## QA checklist
- The page remains understandable without animation and with JavaScript disabled.
- Scroll remains predictable and user-controlled.
- Desktop pinning releases correctly and never traps the visitor.
- Mobile content is reachable by normal touch gestures.
- Images and fonts do not cause layout shifts; call ScrollTrigger.refresh() after layout settles.
- Reduced-motion mode exposes all content immediately.
- No console errors, broken navigation or unintended horizontal overflow.
- Do not claim browser QA unless it was actually performed.
