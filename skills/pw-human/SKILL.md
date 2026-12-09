---
name: pw-human
description: >-
  Human-like Playwright interaction mode: use real Playwright mouse/keyboard
  tools (browser_hover, browser_click, browser_type, no JS el.click() shortcuts)
  with a bright black-and-blue-outline Win11 visual cursor (#pw-human-cursor)
  kept visible throughout the /pw-human session (re-injected after navigations).
  Use ONLY when the user invokes /pw-human or explicitly asks for human mode/cursor.
---

# Playwright Human Mode (`/pw-human`)

When `/pw-human` is active:
1. **Use real Playwright interactions only** (no JS `element.click()` or hidden URL jumps):
   - Infer speed naturally from either `/pw-human <speed>` or plain-language phrases in the user's prompt:
     - `slow` («рухай як людина», «повільно»): `steps: 35` (~800 ms)
     - `normal` (default; «рухай як обично», «нормально»): `steps: 18` (~350 ms)
     - `fast` («рухай швидко», «швидко»): `steps: 6` (~100 ms)
     - `instant` («рухай моментально», «моментально»): direct `browser_hover` -> `browser_click` without extra steps.
   - Use `browser_type` / `browser_press_key` for keyboard input.
2. **Keep the stylish black cursor with blue outline (`#pw-human-cursor`) visible throughout `/pw-human`**:
   - Inject immediately on start AND re-inject after every page navigation or tab switch so it stays visible as often as possible during `/pw-human` (unless `/pw-human off` is used). Place it at a visible starting point (`innerWidth/2, innerHeight/2`) so it appears right away, and track real `mousemove` / `mousedown` events via `browser_evaluate` (uses `createElementNS` for Trusted Types CSP compatibility, `pointer-events: none`):

```js
() => {
  let el = document.getElementById('pw-human-cursor');
  if (!el) {
    el = document.createElement('div');
    el.id = 'pw-human-cursor';
    el.style.cssText = `position:fixed;left:${Math.round(window.innerWidth/2)}px;top:${Math.round(window.innerHeight/2)}px;width:26px;height:26px;pointer-events:none;z-index:2147483647;transform:translate(-3px,-3px);filter:drop-shadow(0 0 4px rgba(59,130,246,0.75));`;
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
  }
  if (!window.__pwHumanCursorBound) {
    window.__pwHumanCursorBound = true;
    window.addEventListener('mousemove', (e) => {
      const c = document.getElementById('pw-human-cursor');
      if (c) { c.style.left = e.clientX + 'px'; c.style.top = e.clientY + 'px'; }
    }, true);
    window.addEventListener('mousedown', () => {
      const c = document.getElementById('pw-human-cursor');
      if (c) c.animate([{ transform: 'translate(-3px,-3px) scale(1)' }, { transform: 'translate(-3px,-3px) scale(0.78)' }, { transform: 'translate(-3px,-3px) scale(1)' }], { duration: 160 });
    }, true);
  }
  return 'pw-human cursor active';
}
```

3. If the user runs `/pw-human off`, remove `#pw-human-cursor` via `browser_evaluate`.
4. Confirm to the user concisely.
