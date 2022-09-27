by M. Nicholas Hoyt

## Introduction

This article will attempt to explain:
1. some of the foundational web accessibility guidelines you should follow in building navigation menus;
2. why you should base the navigation menus you build on the [Disclosure Navigation Menu Example](https://www.w3.org/WAI/ARIA/apg/example-index/disclosure/disclosure-navigation.html) as defined by the [ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/) (APG); and
3. how to implement one or two simple keyboard enhancements borrowed from the [APG Menu | Menu bar](https://www.w3.org/WAI/ARIA/apg/patterns/menu/) pattern that can improve the usability of navigation menus.

The main reasons for recommending these guidelines and APG patterns are:
1. Simplification: HTML and the DOM Event model provide basic keyboard interactivity and structural semantics that support navigation menus if you know what they are and how to use them.
1. Best practices for accessibility: The keyboard interaction model based on the [Disclosure (Show/Hide) Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/) and the Disclosure Navigation Menu Example is the closest match for the expectations of keyboard-only users for interacting with navigation menus.
1. Enhanced usability: The added keyboard enhancements from the Menu pattern improve discoverability and efficiency of navigation.

## What Keyboard-Only Users Expect and Want

Keyboard-only users, like most users, expect that interacting with navigation menus will be easy and intuitive. Because navigation menus are composed of links and buttons (or links with button behavior), which are HTML elements that are interactive by default, the expectation is that a keyboard-only user should be able to traverse the menu system using the Tab and Shift-Tab keys as they would other interactive elements on the page.

Additionally, keyboard-only users benefit from some means of jumping out of a submenu that does not seem to contain what they are looking for, to the next parent menu button, rather than having to traverse all of the remaining items to get there. This makes their user experience more like that of the user who can simply move the mouse pointer to the next button.

## Getting Started: Accessibility Guidelines

There are a few general accessibility guidelines that we should take into account when building navigation menus, before we delve into the disclosure pattern.

Before looking at those guidelines, let us define some menu-related terms used in this article:

* *Navigation Menu*: a hierarchical collection of menu items.

* *Menu Item*: an item in a navigation menu with a label that either describes a direct link to another web page, or a submenu containing additional menu items. We will refer to these as either a simple menu item or a menu button, respectively.

* *Menu Button*: an interactive element that controls a submenu. Often menu buttons are distinguished from simple menu items that only provide a link to another web page by including an arrow or chevron icon indicating that it can interactively show or hide additional content (a submenu).

### Basic Accessibility Guidelines

1. Use HTML list containers (unordered lists: 'ul' elements) and list items ('li' elements) for menus. The navigation menu hierarchy can be expressed by nesting submenu 'ul' elements within 'li' elements. See [WCAG 2.1, S.C. 1.3.1 Info and Relationships](https://www.w3.org/TR/WCAG22/#info-and-relationships).

1. If the top-level menu container is one of the main site navigation menus on the page, you should indicate on the 'ul' element that it has the ARIA role of 'navigation' (role="navigation"). See [Navigation Landmark: ARIA Landmark Example](https://www.w3.org/WAI/ARIA/apg/example-index/landmarks/navigation.html).

1. If there is more than one top-level menu with role="navigation", then each of them should also have the 'aria-label' attribute with a unique descriptive label in order for screen reader users to be able to tell them apart. See [Navigation Landmark: ARIA Landmark Example](https://www.w3.org/WAI/ARIA/apg/example-index/landmarks/navigation.html).

1. Use anchors ('a' elements) within simple menu items as links to other pages.

1. Use buttons ('button' elements) or anchors with href="#" and role="button" for menu buttons.

1. For menu button event handling, use the 'click' event as the trigger for an event listener. See [WCAG 2.1 Technique SCR35: Making actions keyboard accessible by using the onclick event of anchors and buttons](https://www.w3.org/WAI/WCAG21/Techniques/client-side-script/SCR35).

1. Add an event handler to the web page that listens for the Escape key being pressed, and when this happens, close any submenu that is open. See [WCAG 2.1 S.C. 1.4.13 Content on Hover or Focus](https://www.w3.org/TR/WCAG22/#content-on-hover-or-focus).

## The Disclosure Pattern

The main concept behind the disclosure pattern is that an interactive element, typically a button, toggles the visibility of additional content. The button's label (or the link text of an anchor with role="button") describes this additional content.

A native example of this pattern that is built in to HTML is the 'details' element. Its first child element should be the 'summary' element, which will then have disclosure button behavior. The following is an example of this:

```
<details>
  <summary>This is the summary button content. Activate to show details...</summary>
  <p>This is the details content, exclusive of the summary content.<br>
  It is shown or hidden when the summary button is activated.</p>
</details>
```
<hr>
<details style="border: 1px solid #f00">
  <summary>This is the summary button content. Activate to show details...</summary>
  <br>
  <p>&nbsp;&nbsp;&nbsp;This is the details content, exclusive of the summary content.<br>
  &nbsp;&nbsp;&nbsp;It is shown or hidden when the summary button is activated.</p>
</details>
<hr>

When the disclosure pattern is used for navigation menus, each menu button (the interactive element that shows or hides a submenu) should have the following ARIA attributes:

* 'aria-expanded' with the value of 'true' or 'false'. This value will need to be managed through scripting (event handlers) and can be done in tandem with setting the 'display' property of the button's submenu to either 'block' or 'none' (see the 'aria-controls' attribute).
* 'aria-controls' with a value indicating the ID of the submenu container that the button controls. This attribute and its value are useful when writing the script code that determines which submenu to show or hide.

Additionally, each menu button will also need to be associated with an event listener for the 'click' event that shows or hides the button's submenu.

In a nutshell, the two ARIA attributes listed above make scripting the show/hide behavior straightforward. The main actions that need to take place in the script are (1) toggle the value of 'aria-expanded' on the activated button, and then, (2) using the value of the button's 'aria-controls' attribute, get a reference to the button's submenu and toggle its 'display' property.


