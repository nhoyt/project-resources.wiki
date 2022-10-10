by M. Nicholas Hoyt

## Introduction

This article will examine how to build website navigation menus that are accessible to all users, including people with disabilities. To do so, it will emphasize the expectations and needs of keyboard-only users with respect to navigation menus.

In particular, we will cover:

* What keyboard-only users expect regarding the interactive behavior of navigation menus.

* Some of the foundational web accessibility guidelines you should follow in building navigation menus.

* Why you should base the navigation menus you build on the [Disclosure Navigation Menu Example](https://www.w3.org/WAI/ARIA/apg/example-index/disclosure/disclosure-navigation.html) as defined by the [ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/) (APG).

* How to implement one or two simple keyboard enhancements borrowed from the [APG Menu | Menu bar](https://www.w3.org/WAI/ARIA/apg/patterns/menu/) pattern that can improve the usability of navigation menus.

What we hope to gain by following these recommendations are:

* Simplification: HTML and the DOM Event model provide basic keyboard interactivity and structural semantics that support navigation menus. This article will explain what they are and how to use them.

* Best practices for accessibility: The keyboard interaction model based on the [Disclosure (Show/Hide) Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/) and the Disclosure Navigation Menu Example is the closest match for the expectations of keyboard-only users for interacting with navigation menus.

* Enhanced usability: The added keyboard enhancements from the Menu pattern improve discoverability and efficiency of navigation.

## The User Experience

### Expectations of Keyboard-only Users

Keyboard-only users, like most users, expect that interacting with navigation menus will be easy and intuitive. Because navigation menus are composed of links and buttons (or links with button behavior), which are HTML elements that are interactive by default, the expectation is that a keyboard-only user should be able to traverse the menu system using the Tab and Shift-Tab keys as they would other interactive elements on the page.

Additionally, keyboard-only users benefit from some means of jumping out of a submenu that does not seem to contain what they are looking for, to the next parent menu button, rather than having to traverse all of the remaining items to get there. This makes their user experience more like that of the user who can simply move the mouse pointer to the next button.

## Getting Started: Accessibility Guidelines

There are a few general accessibility guidelines that we should take into account when building navigation menus, before we delve into the disclosure pattern. Before examining those guidelines, let us define some menu-related terms used in this article.

### Terminology

* **Navigation Menu**: a hierarchical collection of _menu items_.

* **Menu Item**: an item in a _navigation menu_ with a label that describes either a direct link to another web page, or a _submenu_ containing a group of _menu items_. We will refer to these as either a simple _menu item_ or a _menu button_, respectively.

* **Menu Button**: an interactive element that controls the visibility of a _submenu_. Often _menu buttons_ are distinguished from simple _menu items_ by including an arrow or chevron icon indicating that it can interactively show or hide additional content (i.e., a _submenu_).

* **Submenu**:  a group of _menu items_ that can be shown or hidden by activating a _menu button_. 

### Basic Accessibility Guidelines

1. Use HTML list containers (unordered lists: `ul` elements) and list items (`li` elements) for menus. The navigation menu hierarchy can be expressed by nesting submenu `ul` elements within `li` elements. See [WCAG 2.1, S.C. 1.3.1 Info and Relationships](https://www.w3.org/TR/WCAG22/#info-and-relationships).

2. If the top-level menu container is one of the main site navigation menus on the page, you should indicate on the `ul` element that it has the ARIA role of 'navigation' (`role="navigation"`). See [Navigation Landmark: ARIA Landmark Example](https://www.w3.org/WAI/ARIA/apg/example-index/landmarks/navigation.html).

3. If there is more than one top-level menu with `role="navigation"`, then each of them should also have the `aria-label` attribute with a unique descriptive label in order for screen reader users to be able to tell them apart. See [Navigation Landmark: ARIA Landmark Example](https://www.w3.org/WAI/ARIA/apg/example-index/landmarks/navigation.html).

4. Use anchors (`a` elements) for simple menu items that link directly to other pages.

5. Use buttons (`button` elements) or anchors with `href="#"` and `role="button"` for menu buttons.

6. For menu button event handling, use the `click` event as the trigger for an event listener. See [WCAG 2.1 Technique SCR35: Making actions keyboard accessible by using the onclick event of anchors and buttons](https://www.w3.org/WAI/WCAG21/Techniques/client-side-script/SCR35).

7. Add an event handler to the web page that listens for the Escape key being pressed, and when this happens, close any submenu that is open. See [WCAG 2.1 S.C. 1.4.13 Content on Hover or Focus](https://www.w3.org/TR/WCAG22/#content-on-hover-or-focus).

## The Disclosure Pattern

The basic disclosure pattern is itself quite simple. In this section, we will examine the disclosure pattern in its simplest form, and also how it is used in the context of navigation menus.

The main concept behind the disclosure pattern is that an interactive element, typically a button, is used to toggle the visibility of additional content. The button's label (or the link text of an anchor with role="button") describes this additional content.

Modern HTML has a native element that utilizes this behavior: the 'details' element. Its first child element should be the 'summary' element, which will then have disclosure button behavior.

## Disclosure Navigation Menu

For website navigation menus, the disclosure navigation menu pattern provides what keyboard-only users expect: Tabbing through menu lists and pressing Enter or Spacebar to activate a menu item (i.e., either a menu button that expands or collapses a submenu, or a menu item link that takes you to another page).

The key concepts for this pattern are ‘toggling’ and 'tabbing': menu buttons toggle the visibility of their submenus, and the primary keyboard interaction for the traversal of menus and submenus is tabbing.

## Keyboard Enhancements

Although the Disclosure Navigation Menu implementation as described in the WAI-ARIA APG 1.2 example/specification uses Arrow keys for navigating within menus in the same way that Tab and Shift-Tab are used, there is a simple enhancement borrowed from the ARIA Menu/Menubar pattern that can provide a couple of convenient shortcuts for keyboard users navigating lengthy submenus.

When the top-level menu button orientation is horizontal and you are within a submenu, the Up- and Down-Arrow keys function exactly like the Shift-Tab  and Tab keys do: they move focus to the previous or next menu item. In contrast to this, the Left- and Right-Arrow keys now act as shortcut keys to take you directly to the previous or next parent item in the hierarchy.

When the top-level menu button orientation is vertical and you are within a  submenu, the arrow key functions are reversed: the Left- and Right-Arrow keys move focus to the previous or next menu item, and the Up- and Down-Arrow keys act as shortcut keys to take you directly to the previous or next parent item in the hierarchy.

Without this keyboard enhancement/shortcut, you have to use Tab/Shift-Tab or the Arrow keys sequentially through an entire submenu to get to the next (or previous) top-level menu button, unless you use the Escape key to close the submenu and place focus on its menu button.

## Conclusions
