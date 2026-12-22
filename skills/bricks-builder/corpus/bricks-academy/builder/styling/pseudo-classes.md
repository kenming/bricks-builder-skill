---
title: "Styling Element States & Parts"
description: "Style different element states and parts in Bricks with pseudo-classes, pseudo-elements, and responsive variants."
canonical: "https://academy.bricksbuilder.io/builder/styling/pseudo-classes/"
markdownUrl: "https://academy.bricksbuilder.io/builder/styling/pseudo-classes.md"
pageType: "article"
section: "builder"
category: "styling"
lastmod: "2026-12-21T13:28:00.000Z"
---
Bricks lets you apply different styles to an element depending on its state (such as on mouse `:hover` or a `:visited` link) via pseudo-classes.

You can also apply different styles to specific parts of an element via pseudo-elements. Such as the `::first-letter` or the `::first-line`.

The video below shows how to work with pseudo-classes & pseudo-elements in Bricks (1.3.5+) and how you can add pseudo keywords yourself to Bricks:



https://youtu.be/38tXZSkw40U

<figcaption>

How to work with pseudo-classes & pseudo-elements in Bricks.

</figcaption>



:::note
You can style pseudo-classes and pseudo-elements on individual elements, global classes, and in Theme Styles.
:::

## How to edit a specific element state or part of an element

Click the cursor icon (**Selectors**) next to the selector field in the Element panel to toggle the pseudo-class menu:

![](imgs/toggle-pseudo-classes-1-0415f4de69.png)

Click the text input to reveal all available pseudo-classes & pseudo-elements:

![](imgs/default-pseudo-classes-7b9debe29d.png)

## How to create your own pseudo-classes & pseudo-elements

By default, Bricks shows `:hover`, `:active` and `:focus` pseudo-classes, but you can add other pseudo-classes or pseudo-elements yourself.

Simply type out the pseudo-class or pseudo-element you want to create (such as `:visited`) and press enter or click the little save icon:

![](imgs/adding-other-pseudo-classes-bba1965b3d.png)

## Edit styles for element states or parts

Click the **Selectors** icon next to the selector field to open the pseudo-class menu. Another click inside the text input reveals all available pseudo-classes & -elements. Select the one you want to edit.

![](imgs/edit-styles-7d788092e7.png)

The "active" pseudo keyword will now show highlighted in the right corner. The **Selectors** icon will appear highlighted as well, indicating you're now editing the styles for a pseudo-class or pseudo-element:

![](imgs/edit-states-styles-7966375d71.png)

In Bricks 2.5, use `%selector%` in an element’s **Style > CSS > Custom CSS** field to include the active pseudo-class. With `:hover` selected, for example, `%selector% { opacity: 0.8; }` changes the opacity on hover. See [Element-Specific Custom CSS](/builder/features/custom-code/#custom-css) for an example that also targets a child selector.

At this point, changing the styles controls will only affect the active pseudo-class or pseudo-element. To leave the state, open the Selectors menu and click it again. Avoid using X if you want to keep editing the active global class: X also deselects the class, so further changes apply to the element ID.

After that, you'll notice the input will show a little indicator of how many pseudo-classes or pseudo-elements are configured to this element or theme style:

![](imgs/pseudo-classes-assigned-31e8a1bd4d.png)

To clear the styles associated with a pseudo-class or a pseudo-element, open the dropdown list where you'll notice a little dot indicator for the states that have styles associated with them. To clear the styles of a specific state, click the dot indicator:

![](imgs/clear-styles-pseudo-classes-b15c0266a6.png)

## Deleting pseudo keywords

You can delete custom-added pseudo-classes or pseudo-elements (except the ones Bricks adds by default).

To do so, open the pseudo-class menu, reveal the dropdown, hover with your mouse over the pseudo keyword you want to delete. Then click the "bin" icon.

![](imgs/delete-pseudo-class-bd1d86ee25.png)

:::note
Deleting a custom pseudo keyword removes it from the list site-wide. Existing styles are kept. Add the keyword again to edit those styles.
:::

## Example 1: Style a child class when a parent is hovered

Let's say there's a Div having a Heading element and that the heading has a class called `text--blue` with blue color text. Now you want to change the heading text to a different color when the Div is hovered.

For this:

1. Set a padding of say 40px all around for the Div element so the end result can be seen.
2. Select the Div.
3. Click the **Selectors** icon.
4. Click in the input field.
5. Type `:hover .text--blue` and hit return or click the Save (floppy) icon.
6. With the Div element still as the current element that is selected, go to STYLE → TYPOGRAPHY, click the Color control's circle and set your desired color.

Save and check the frontend. Hovering the Div should change the heading color.

Resources (list of available pseudo keywords):

[https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes)

[https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-elements](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-elements)
