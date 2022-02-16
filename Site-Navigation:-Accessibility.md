## Keyboard Support

The navigation component supports keyboard interaction modeled after the behavior described in the [WAI-ARIA Navigation Menu design pattern](https://w3c.github.io/aria-practices/examples/disclosure/disclosure-navigation.html), which respects users' general expectations for the behavior of links in a global navigation. To this end, the implementation permits tab focus on each of the top-level menu items.

The implementation also adds a few keyboard enhancements using cursor keys which are based on users' expectations for the behavior of menus as described in the [ARIA Menu or Menu Bar pattern](https://w3c.github.io/aria-practices/#menu).

When one of the menu items has focus, pressing the `Enter` key, `Spacebar`, `Down Arrow` or `Up Arrow` will open the submenu panel (dropdown), and pressing the `Left Arrow` or `Right Arrow` key will shift focus to the adjacent (previous or next) menu item.

Links within the submenu panels are included in the tab order when the panel is open. They can also be navigated with the cursor keys `Down Arrow`, `Up Arrow`, `Home` and `End`.

Pressing the `Escape` key closes the submenu and restores focus to the parent menu item.

### Implementation Details

<table>
<thead>
<tr><th>Key</th><th>Action</th></tr>
</thead>
<tbody>
<tr>
<td>Tab<br>Shift&nbsp;+&nbsp;Tab</td>
<td>Moves keyboard focus among top-level buttons, and if a dropdown is open, into and through links in the dropdown.</td>
</tr>

<tr>
<td>Space or Enter</td>
<td>
<ul>
<li>If focus is on a disclosure button, activates the button, which toggles the visibility of the dropdown.</li>
<li>If focus is on a link:
<ul>
<li>If any link has `aria-current` set, removes it.</li>
<li>Sets `aria-current="page"` on the focused link.</li>
<li>Activates the focused link.</li>
</ul>
</li>
</ul>
</td>
</tr>

<tr>
<td>Escape</td>
<td>If a dropdown is open, closes it and sets focus on the button that controls that dropdown.</td>
</tr>

<tr>
<td>Down Arrow</td>
<td>
<ul>
<li>If focus is on a button and its dropdown is collapsed, opens the dropdown and moves focus to the first link in the dropdown.</li>
<li>If focus is on a button and its dropdown is expanded, moves focus to the first link in the dropdown.</li>
<li>If focus is on a link, and it is not the last link, moves focus to the next link.</li>
</ul>
</td>
</tr>

<tr>
<td>Up Arrow</td>
<td>
<ul>
<li>If focus is on a button and its dropdown is collapsed, opens the dropdown and moves focus to the last link in the dropdown.</li>
<li>If focus is on a button and its dropdown is expanded, moves focus to the last link in the dropdown.</li>
<li>If focus is on a link, and it is not the first link, moves focus to the previous link.</li>
</ul>
</td>
</tr>

<tr>
<td>Right Arrow</td>
<td>
<ul>
<li>If focus is on a button and its dropdown is collapsed, moves focus to the next button.</li>
<li>If focus is on a button and its dropdown is expanded, closes the dropdown and moves focus to the next button.</li>
<li>If focus is on a link in a dropdown, closes the dropdown and moves focus to the next button.</li>
</ul>
</td>
</tr>

<tr>
<td>Left Arrow</td>
<td>
<ul>
<li>If focus is on a button and its dropdown is collapsed, moves focus to the previous button.</li>
<li>If focus is on a button and its dropdown is expanded, closes the dropdown and moves focus to the previous button.</li>
<li>If focus is on a link in a dropdown, closes the dropdown and moves focus to the previous button.</li>
</ul>
</td>
</tr>

<tr>
<td>Home (optional)</td>
<td>
<ul>
<li>If focus is on a button, and it is not the first button, moves focus to the first button.</li>
<li>If focus is on a link, and it is not the first link, moves focus to the first link.</li>
</ul>
</td>
</tr>

<tr>
<td>End (optional)</td>
<td>
<ul>
<li>If focus is on a button, and it is not the last button, moves focus to the last button.</li>
<li>If focus is on a link, and it is not the last link, moves focus to the last link.</li>
</ul>
</td>
</tr>

</tbody>
</table>

## Screen Reader Support

The WAI-ARIA Roles, Properties and States used in this implementation are also based on the WAI-ARIA Disclosure Navigation Menu design pattern, so that menu behavior better aligns with screen reader users' expectations for global navigation.

We don't use role="menu" for the menu container and role="menuitem" for each of the links therein, because if we do, assistive technology will no longer interpret the links as links, but instead, as menu items, and the links in our global navigation will no longer show up when a screen reader user executes a shortcut command to bring up a list of links in the page.

### ARIA Properties and States

<table>
<thead>
<tr><th>Attribute</th><th>Element</th><th>Usage</th></tr>
</thead>
<tbody>

<tr>
<td>aria-controls="IDREF"</td>
<td>button</td>
<td>The disclosure button controls visibility of the container identified by the IDREF value.</td>
</tr>

<tr>
<td>aria-expanded="false"</td>
<td>button</td>
<td>
<ul>
<li>Indicates that the container controlled by the disclosure button is hidden.</li>
<li>CSS attribute selectors (e.g. [aria-expanded="false"]) are used to synchronize the visual states with the value of the aria-expanded attribute.</li>
</ul>
</td>
</tr>

<tr>
<td>aria-expanded="true"</td>
<td>button</td>
<td>
<ul>
<li>Indicates that the container controlled by the disclosure button is visible.</li>
<li>CSS attribute selectors (e.g. [aria-expanded="true"]) are used to synchronize the visual states with the value of the aria-expanded attribute.</li>
</ul>
</td>
</tr>

<tr>
<td>aria-current="page"</td>
<td>a</td>
<td>Indicates that the page referenced by the link is currently displayed.</td>
</tr>

</tbody>
</table>

## Attributions

Much of the explanatory information in this document is borrowed from Adobe's [Accessible Mega Menu](https://adobe-accessibility.github.io/Accessible-Mega-Menu/) example.

Implementation details (information in the above tables) are based on, with some modifications, the [WAI-ARIA Navigation Menu design pattern](https://w3c.github.io/aria-practices/examples/disclosure/disclosure-navigation.html).
