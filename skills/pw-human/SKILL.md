---
name: pw-human
description: >-
  Human-like Playwright interaction mode: use real Playwright mouse/keyboard
  tools (browser_hover, browser_click, browser_type, no JS el.click() shortcuts)
  with a bright black-and-blue-outline Win11 visual cursor (#pw-human-cursor)
  kept visible and smoothly animated throughout the /pw-human session, then
  removed when finished. Use ONLY when the user invokes /pw-human or
  explicitly asks for human mode/cursor.
---

# Playwright Human Mode (`/pw-human`)

When `/pw-human` is active:
1. **Use real Playwright interactions only** (no JS `element.click()` or hidden URL jumps):
   - Infer speed naturally from either `/pw-human <speed>` or plain-language phrases in the user's prompt:
     - `slow` («рухай як людина», «повільно»): `steps: 35`, `transitionMs: 700`
     - `normal` (default; «рухай як обично», «нормально»): `steps: 18`, `transitionMs: 350`
     - `fast` («рухай швидко», «швидко»): `steps: 6`, `transitionMs: 120`
     - `instant` («рухай моментально», «моментально»): `steps: 1`, `transitionMs: 0` (direct `browser_hover` -> `browser_click`).
   - Use `browser_type` / `browser_press_key` for keyboard input.
2. **Batch consecutive obvious actions (avoid wasted LLM turns)**:
   - Whenever the next sequence of actions is known (e.g., clicking 2-3 buttons with delays, filling a form and submitting, or waiting for an animation/transition), batch them in **one turn**:
     - Either queue multiple `browser_hover` / `browser_click` / `browser_type` / `browser_wait_for` calls together in one turn,
     - Or use `browser_run_code_unsafe` to run a multi-step sequence with real `page.mouse.move(x, y, { steps })`, `page.mouse.click(x, y)`, and `page.waitForTimeout(ms)` in a single call without extra LLM round-trips.
3. **Keep `#pw-human-cursor` visible & smoothly animated during `/pw-human`**:
   - Inject immediately on start AND re-inject after every page navigation or tab switch.
   - Because single MCP `browser_hover` / `browser_click` calls jump the pointer in 1 step, apply a CSS `transition` on `left` and `top` (`transitionMs`) plus a click pulse + ripple on `mousedown` so cursor movement is always clearly visible (uses `createElementNS` for Trusted Types CSP compatibility, `pointer-events: none`):

```js
() => {
  const transitionMs = 350; // 700 (slow), 350 (normal), 120 (fast), 0 (instant)
  let el = document.getElementById('pw-human-cursor');
  if (!el) {
    el = document.createElement('div');
    el.id = 'pw-human-cursor';
    el.style.cssText = `position:fixed;left:${Math.round(window.innerWidth/2)}px;top:${Math.round(window.innerHeight/2)}px;width:26px;height:26px;pointer-events:none;z-index:2147483647;transform:translate(-3px,-3px);transition:left ${transitionMs}ms cubic-bezier(0.22,1,0.36,1),top ${transitionMs}ms cubic-bezier(0.22,1,0.36,1);filter:drop-shadow(0 0 4px rgba(59,130,246,0.75));`;
    const svg = document.createElementNS('http://www.w3.org/2000/svg', 'svg');
    svg.setAttribute('viewBox', '0 0 24 24');
    svg.setAttribute('width', '26');
    svg.setAttribute('height', '26');
    const path = document.createElementNS('http://www.w3.org/2000/svg', 'path');
    path.setAttribute('d', 'M5.5 3.21V20.8c0 .45.54.67.85.35l4.86-4.86a.5.5 0 0 1 .35-.15h6.87a.5.5 0 0 0 .35-.85L6.35 2.85a.5.5 0 0 0-.85.35Z');
    path.setAttribute('fill', '#0b0b0d');
    path.setAttribute('stroke', '#3b82f6');
    path.setAttribute('stroke-width', '1.8');
    path.setAttribute('stroke-linejoin', 'round');
    svg.appendChild(path);
    el.appendChild(svg);
    document.documentElement.appendChild(el);
  } else {
    el.style.transition = `left ${transitionMs}ms cubic-bezier(0.22,1,0.36,1),top ${transitionMs}ms cubic-bezier(0.22,1,0.36,1)`;
  }
  if (!window.__pwHumanCursorBound) {
    window.__pwHumanCursorBound = true;
    window.addEventListener('mousemove', (e) => {
      const c = document.getElementById('pw-human-cursor');
      if (c) { c.style.left = e.clientX + 'px'; c.style.top = e.clientY + 'px'; }
    }, true);
    window.addEventListener('mousedown', (e) => {
      const c = document.getElementById('pw-human-cursor');
      if (c) {
        c.animate([{ transform: 'translate(-3px,-3px) scale(1)' }, { transform: 'translate(-3px,-3px) scale(0.75)' }, { transform: 'translate(-3px,-3px) scale(1)' }], { duration: 180 });
        const ripple = document.createElement('div');
        ripple.style.cssText = `position:fixed;left:${e.clientX}px;top:${e.clientY}px;width:10px;height:10px;border-radius:9999px;border:2px solid #3b82f6;pointer-events:none;z-index:2147483646;transform:translate(-50%,-50%);`;
        document.documentElement.appendChild(ripple);
        const anim = ripple.animate([{ transform: 'translate(-50%,-50%) scale(0.5)', opacity: 0.9 }, { transform: 'translate(-50%,-50%) scale(2.8)', opacity: 0 }], { duration: 360, easing: 'ease-out' });
        anim.onfinish = () => ripple.remove();
      }
    }, true);
  }
  return 'pw-human cursor active';
}
```

4. **Clean up on finish or `/pw-human off`**:
   - Always remove `#pw-human-cursor` via `browser_evaluate` (`() => { document.getElementById('pw-human-cursor')?.remove(); return 'removed'; }`) as soon as the `/pw-human` task finishes (and whenever the user runs `/pw-human off`).
5. Confirm to the user concisely.
