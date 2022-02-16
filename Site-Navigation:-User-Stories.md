## Navigation Menu

Essential use cases (aka user stories) for the navigation menu component

### Background

A *navigation menu* is defined as a list of *top-level menu buttons*, each of which consists of either a simple button with a label that controls a submenu, or a *split button* that contains both a label, which serves as a link to another page, and an *icon button* (typically a downward-pointing chevron) that controls a submenu.

A *submenu* is an ordered list of menu items, each of which is either a link to another page, or a *submenu button* that controls a sub-submenu. The latter typically includes a visual indicator, such as a right-pointing chevron icon, to show that it controls (opens and closes) a submenu.

In the ARIA disclosure pattern, a submenu is hidden by default, and only becomes visible when its control button is activated.

### Notes

* A *menu button*, whether top-level or within a submenu, is also known as a *disclosure button*.

* A *submenu* is also known as a *dropdown*.

* Generic format for user stories: “As a ______ , I want to ______ , so that / in order to ______ .”

### User Stories

As a keyboard-only user, I want to ...

1. select/navigate to the first menu button in the main menubar
    * in order to explore the contents of the navigation menus from the top level
    * so that I can drill down into its submenu in order to select/navigate to one of its links (menu items)

1. open the submenu of the menu button I have navigated to (am currently on)
    * so that I can examine its submenu items
    * in order to select/navigate to one of its links

1. navigate to another menu button from the menu button I am currently on (currently selected menu button)
    * so that I can examine its submenu items
    * in order to select/navigate to one of its links

1. close the submenu I am currently in and navigate from my previous position (before I navigated into the submenu)
    * so that I can navigate to another (top level) menu button
    * in order to navigate beyond the menubar (i.e. out of the navigation menu and into the page)

## Keyboard Support

<table>
<thead>
<tr><th>Action</th><th>Key</th></tr>
</thead>
<tbody>
<tr>
<td>Moves keyboard focus among top-level buttons, and if a dropdown is open, into and through links in the dropdown.</td>
<td>`Tab`<br>`Shift&nbsp;+&nbsp;Tab`</td>
</tr>

<tr>
<td>If focus is on a disclosure button, activates the button, which toggles the visibility of the dropdown.</td>
<td>`Space` or `Enter`</td>
</tr>

<tr>
<td>If focus is on a link:
<ul>
<li>If any link has `aria-current` set, removes it.</li>
<li>Sets `aria-current="page"` on the focused link.</li>
<li>Activates the focused link.</li>
</ul>
</td>
<td>`Space` or `Enter`</td>
</tr>

<tr>
<td>If a dropdown is open, closes it and sets focus on the button that controls that dropdown.</td>
<td>`Escape`</td>
</tr>

<tr>
<td></td>
<td></td>
</tr>

<tr>
<td></td>
<td></td>
</tr>

<tr>
<td></td>
<td></td>
</tr>

</tbody>
</table>

