by M. Nicholas Hoyt

## Introduction

This article will attempt to explain, first, some of the foundational web accessibility guidelines you should follow in building navigation menus; second, why you should base navigation menus you implement on the [Disclosure Navigation Menu Example](https://www.w3.org/WAI/ARIA/apg/example-index/disclosure/disclosure-navigation.html) as defined by the [ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/) (APG); and third, one or two simple keyboard enhancements borrowed from the [APG Menu | Menu bar](https://www.w3.org/WAI/ARIA/apg/patterns/menu/) pattern that can improve the usability of navigation menus.

The main reasons for advocating these guidelines and APG patterns are:
1. HTML and the DOM Event model provide basic keyboard interactivity and structural semantics that support navigation menus if you know what they are and how to use them.
1. The keyboard interaction model based on the [Disclosure (Show/Hide) Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/) and the Disclosure Navigation Menu Example is the closest match for the expectations of keyboard-only users for interacting with navigation menus.
1. The added keyboard enhancements from the Menu pattern improve discoverability and efficiency of navigation.

## What Keyboard-Only Users Expect and Want

Keyboard-only users, like most users, expect that interacting with navigation menus will be easy and intuitive. Additionally, keyboard-only users benefit from some means of jumping out of a submenu that does not seem to contain what they are looking for, rather than having to traverse all of the remaining items to get to the next menu button. In terms of affordance, this would be similar to what sighted pointing device users can do by simply moving the pointer out of a submenu and clicking on another menu button.

Additionally, for keyboard-only uses, as for other users, the user experience is improved when it includes streamlined behaviors in the form of keyboard affordances that will relocate focus within the menu system to the next or previous parent menu button.

Another important factor in understanding what keyboard-only users expect is context. Because our focus is navigation menus on web pages, our context for these menus is HTML. Because navigation menus are hierarchical lists of links, and, by default, links are focusable and in the tab order, the clear expectation is that a keyboard-only user should be able to traverse the menu system using the Tab and Shift-Tab keys as they would any other links on the page.

## Getting Started: Accessibility Guidelines

There are a few general accessibility guidelines that we should take into account when building navigation menus, before we delve into the disclosure pattern.

Before looking at those guidelines, let us define some menu-related terms used in this article:

* *Navigation Menu*: a hierarchical collection of menu items.

* *Menu Item*: an item in a navigation menu with a label that either describes a direct link to another web page, or a submenu containing additional menu items. We will refer to these as either a simple menu item or a menu button, respectively.

* *Menu Button*: an interactive element that controls a submenu. Often menu buttons are distinguished from simple menu items that only provide a link to another web page by including an arrow or chevron icon indicating that it can interactively show or hide additional content (a submenu).

### Basic Accessibility Guidelines

1. Use HTML list containers (unordered lists: 'ul' elements) and list items ('li' elements) for menus. The navigation menu hierarchy can be expressed by nesting submenu 'ul' elements within 'li' elements.

1. If the top-level menu container is one of the main site navigation menus on the page, you should indicate on the 'ul' element that it has the ARIA role of 'navigation' (role="navigation"). [add link to ARIA role]

1. If there is more than one top-level menu with role="navigation", then each of them should also have the 'aria-label' attribute with a unique descriptive label in order for screen reader users to be able to tell them apart.

1. Use anchors ('a' elements) within simple menu items as links to other pages.

1. Use anchors (with href="#" and role="button") or buttons ('button' elements) for menu buttons. [add link to ARIA role]

1. For menu button event handling, use the 'click' event as the trigger for an event listener. [add link WCAG 2.1 SC]

1. Add an event handler to the web page that listens for the Escape key being pressed, and when this happens, close any submenu that is open. [add link WCAG 2.1 SC]

## The Disclosure Pattern

The main concept behind the disclosure pattern is that an interactive element, typically a button, toggles the visibility of additional content. The button's label (or the link text of an anchor with role="button") describes this additional content.

A native example of this behavior that is built in to HTML is the 'details' element, whose first child element is the 'summary' element.

When the disclosure pattern is used for navigation menus, each menu button (the interactive element that shows or hides a submenu) should have the following ARIA attributes:

* 'aria-expanded' with the value of 'true' or 'false'. This value will need to be managed through scripting (event handlers) and can be done in tandem with setting the 'display' property of the button's submenu to either 'block' or 'none' (see the 'aria-controls' attribute).
* 'aria-controls' with a value indicating the ID of the submenu container that the button controls. This attribute and its value are useful when writing the script code that determines which submenu to show or hide.

Additionally, each menu button will also need to be associated with an event listener for the 'click' event that shows or hides the button's submenu.

In a nutshell, the two ARIA attributes listed above make scripting the show/hide behavior straightforward. The main actions that need to take place in the script are setting the value of 'aria-expanded' on the activated button, and then, via the 'aria-controls' attribute, determining which submenu should have its 'display' property toggled.

