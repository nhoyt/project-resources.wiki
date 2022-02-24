The [web-illinois/toolkit](https://github.com/web-illinois/toolkit) `il-nav` component and its related sub-components support the keyboard interaction model described in the [WAI-ARIA Navigation Menu design pattern](https://w3c.github.io/aria-practices/examples/disclosure/disclosure-navigation.html), which respects users' general expectations for the behavior of links in a global navigation menu.

The following table provides details on the behaviors of this keyboard interaction model as a series of `user stories` that depend upon (1) where keyboard focus currently is within the navigation menu and/or the state of an associated dropdown menu, and (2) given those conditions, what results can be obtained by pressing various keys.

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
<td>a dropdown menu is open</td>
<td>close the dropdown menu and move focus to the button that controls that menu</td>
<td><em>escape</em></td>
</tr>

<tr>
<td rowspan="4">focus is on a menu button <strong>and</strong> its dropdown menu is collapsed</td>
<td>move focus to the next button</td>
<td><em>tab</em> or <em>right-arrow</em></td>
</tr>

<tr>
<td>move focus to the previous button</td>
<td><em>shift-tab</em> or <em>left-arrow</em></td>
</tr>

<tr>
<td>open the dropdown and move focus to the first menu item</td>
<td><em>down-arrow</em></td>
</tr>

<tr>
<td>open the dropdown and move focus to the last menu item</td>
<td><em>up-arrow</em></td>
</tr>

<tr>
<td rowspan="4">focus is on a menu button <strong>and</strong> its dropdown menu is expanded</td>
<td>move focus to the first menu item in the dropdown menu</td>
<td><em>tab</em> or <em>down-arrow</em></td>
</tr>

<tr>
<td>move focus to the last menu item in the dropdown menu</td>
<td><em>up-arrow</em></td>
</tr>

<tr>
<td>close the dropdown and move focus to the next menu button</td>
<td><em>right-arrow</em></td>
</tr>

<tr>
<td>close the dropdown and move focus to the previous menu button</td>
<td><em>shift-tab</em> or <em>left-arrow</em></td>
</tr>

<tr>
<td>focus is on a menu link</td>
<td>activate the focused link</td>
<td><em>enter</em> or <em>spacebar</em></td>
</tr>

<tr>
<td>focus is on a menu link <strong>and it is not</strong> the last link</td>
<td>move focus to the next link</td>
<td><em>tab</em> or <em>down-arrow</em></td>
</tr>

<tr>
<td>focus is on a menu link <strong>and it is not</strong> the first link</td>
<td>move focus to the previous link</td>
<td><em>shift-tab</em> or <em>up-arrow</em></td>
</tr>

<tr>
<td>focus is on a menu link <strong>and it is</strong> the last link</td>
<td>close the dropdown menu and move focus to the next menu button</td>
<td><em>tab</em></td>
</tr>

<tr>
<td>focus is on a menu link <strong>and it is</strong> the first link</td>
<td>move focus to the menu button that controls the dropdown menu, leaving the dropdown menu open</td>
<td><em>shift-tab</em></td>
</tr>

</tbody>
</table>
