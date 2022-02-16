## Overview

This resource documents the interactive behavior of the 'navigation' component, which provides site navigation comprising a labeled hierarchical structure of links to other web pages.

The proposed interaction design choices for 'navigation' at the device level (keyboard, pointing device, touch) come from the [ARIA Disclosure Navigation Menu example](https://w3c.github.io/aria-practices/examples/disclosure/disclosure-navigation.html), which in turn is based on the [ARIA Disclosure pattern](https://w3c.github.io/aria-practices/#disclosure). The design also incorporates several keyboard enhancements taken from the [ARIA Menu or Menu Bar Pattern](https://w3c.github.io/aria-practices/#menu), achieved by enabling a few cursor key shortcuts.

## Features

* Since this set of disclosure buttons controls visibility of navigation links for a particular web site, the list that contains them is wrapped in a `navigation landmark` with the website name as its ARIA label.

* Inside the `navigation landmark`, the menu hierarchy is marked up as a set of `unordered lists`. The semantics of the list structure communicates the hierarchy of the navigation system to assistive technology users.

* The top-level set of buttons is in a list of with n items, and the set of links controlled by each button is contained within a list nested inside the item with the controlling button.

* If a dropdown is open and focus is inside the navigation region, pressing `Esc` will close the dropdown. Moving focus out of the navigation region also closes an open dropdown. Implementing this `Esc` behavior is necessary to meet the WCAG 2.1 1.4.13: Content on Hover or Focus criterion.

* The visual indicator of the show/hide state is created using CSS ::after pseudo element border styles so the caret is reliably rendered in high contrast mode of operating systems and browsers.

Optional navigation keys (Arrow keys, Home, and End):

* Implementing the optional arrow key support prevents the default page scroll behavior when focus is contained within the navigation region.

* Optional navigation key support is primarily for the benefit of keyboard users who are not running a screen reader. Screen readers that have both reading and interaction modes intercept these navigation keys and do not pass them to the page when the screen reader is in reading mode. When interacting with this example, such screen readers are typically in reading mode because this example does not use a widget role that triggers screen reader interaction mode.

* If implemented, the optional navigation keys supplement, but do not replace, tabbing among buttons and links. This is because the buttons and links are not contained by an element with a widget role, such as grid, that is expected to occupy only one stop in the page Tab sequence and manage focus for all its descendants.



### WAI-ARIA Authoring Practices 1.2 Resources

* [Disclosure Pattern (Show/Hide)](https://w3c.github.io/aria-practices/#disclosure)
* [Example Disclosure Navigation Menu](https://w3c.github.io/aria-practices/examples/disclosure/disclosure-navigation.html)

