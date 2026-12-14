# Scroll-Driven Animations

These classes drive an enter or exit animation by scroll position instead of time. They are opt-in: a class you don't use adds nothing to your CSS.

Add one `timeline-*` class next to `animate-in` or `animate-out`, and optionally one `range-*` class to pick the part of the scroll that plays the animation. They sort after `animate-*`, so they win over the reset in the `animation` shorthand without `!important`.

## Recipes

A sticky header whose background fades in over the first 160px of page scroll:

```html
<header class="sticky top-0">
  <div
    class="animate-in fade-in timeline-scroll range-[0px_160px] fill-mode-both absolute inset-0 -z-10 bg-white shadow"
  ></div>
  ...
</header>
```

A card that fades and slides in while it enters the viewport:

```html
<div class="animate-in fade-in slide-in-from-bottom-16 timeline-view range-entry fill-mode-both">
  ...
</div>
```

`fill-mode-both` keeps the first keyframe before the range and the last one after it. Without it the element shows its normal styles outside the range.

## Duration and delay

Under a scroll or view timeline the animation fills its range, whatever `duration-*` says: `duration-150`, `duration-1000` and `animation-duration: auto` play the same.

`delay-*` still counts: the delay takes its share of the range in proportion to the duration, so `delay-500` with the default 150ms leaves the animation only the last part of the scroll. Use `range-start-*` to start later instead.

## Browser support

Scroll-driven animations work in Chromium-based browsers and in Safari 26+. Firefox has them behind a flag (`layout.css.scroll-driven-animations.enabled`). Older browsers ship with a disclaimer: they ignore these classes, and the element animates on time as it does today. See [`animation-timeline`][MDN_Timeline] and [`animation-range`][MDN_Range] on MDN.

## `timeline-*`

Sets [`animation-timeline`][MDN_Timeline].

<table>
<thead>
<tr>
<th>Class</th>
<th>Styles</th>
</tr>
</thead>
<tbody>
<tr>
<td>

`timeline-scroll`

</td>
<td>

```css
animation-timeline: scroll();
```

</td>
</tr>
<tr>
<td>

`timeline-scroll-x`, `timeline-scroll-y`, `timeline-scroll-block`, `timeline-scroll-inline`

</td>
<td>

```css
animation-timeline: scroll(x); /* or y, block, inline */
```

</td>
</tr>
<tr>
<td>

`timeline-view`

</td>
<td>

```css
animation-timeline: view();
```

</td>
</tr>
<tr>
<td>

`timeline-view-x`, `timeline-view-y`, `timeline-view-block`, `timeline-view-inline`

</td>
<td>

```css
animation-timeline: view(x); /* or y, block, inline */
```

</td>
</tr>
<tr>
<td>

`timeline-none`

</td>
<td>

```css
animation-timeline: none;
```

</td>
</tr>
<tr>
<td>

`timeline-auto`

</td>
<td>

```css
animation-timeline: auto;
```

</td>
</tr>
<tr>
<td>

`timeline-(<custom-property>)`

</td>
<td>

```css
animation-timeline: var(<custom-property>);
```

</td>
</tr>
<tr>
<td>

`timeline-[<value>]`

</td>
<td>

```css
animation-timeline: <value>;
```

</td>
</tr>
</tbody>
</table>

## `range-*`

Sets [`animation-range`][MDN_Range], or one of its edges.

<table>
<thead>
<tr>
<th>Class</th>
<th>Styles</th>
</tr>
</thead>
<tbody>
<tr>
<td>

`range-cover`, `range-contain`, `range-entry`, `range-exit`, `range-entry-crossing`, `range-exit-crossing`

</td>
<td>

```css
animation-range: cover; /* or contain, entry, exit, entry-crossing, exit-crossing */
```

</td>
</tr>
<tr>
<td>

`range-(<custom-property>)`

</td>
<td>

```css
animation-range: var(<custom-property>);
```

</td>
</tr>
<tr>
<td>

`range-[<value>]`

</td>
<td>

```css
animation-range: <value>; /* e.g. range-[entry_25%_cover_50%] */
```

</td>
</tr>
<tr>
<td>

`range-start-*`

</td>
<td>

```css
animation-range-start: <value>; /* normal, cover, contain, entry, exit, entry-crossing, exit-crossing, (<custom-property>) or [<value>] */
```

</td>
</tr>
<tr>
<td>

`range-end-*`

</td>
<td>

```css
animation-range-end: <value>; /* the same values as range-start-* */
```

</td>
</tr>
</tbody>
</table>

Use either one `range-*` shorthand or the `range-start-*`/`range-end-*` pair on an element, not both: Tailwind sorts these classes by name, so the shorthand can land after an edge class and reset it.

There is no bare `timeline` or `range` class, and no `timeline-start` or `timeline-end`, so daisyUI's `timeline` and `range` components keep their names.

<!-- Links -->

[MDN_Timeline]: https://developer.mozilla.org/en-US/docs/Web/CSS/animation-timeline
[MDN_Range]: https://developer.mozilla.org/en-US/docs/Web/CSS/animation-range
