
### As a keyboard-only user…
<table>
<thead>
<tr><th>when…</th><th>I want to…</th><th>by pressing…</th></tr>
</thead>
<tbody>
<tr>
<td>focus is on a menu button</td>
<td>toggle the visibility of its dropdown menu</td>
<td><em>enter</em> or <em>spacebar</em></td>
</tr>

<tr>
<td>focus is on a menu button <strong>and</strong> its dropdown menu is collapsed</td>
<td>navigate to the first menu item in the dropdown menu</td>
<td><em>down-arrow</em></td>
</tr>

<tr>
<td>focus is on a menu button <strong>and</strong> its dropdown menu is expanded</td>
<td>navigate to the first menu item in the dropdown menu</td>
<td><em>tab</em> or <em>down-arrow</em></td>
</tr>

<tr>
<td>focus is on a menu link</td>
<td>navigate to the next link</td>
<td><em>tab</em> or <em>down-arrow</em></td>
</tr>

<tr>
<td>focus is on a menu link</td>
<td>activate/follow the link</td>
<td><em>enter</em> or <em>spacebar</em></td>
</tr>

</tbody>
</table>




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
