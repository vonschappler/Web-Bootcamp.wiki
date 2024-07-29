## Using flex (`display: flex`)

Even though most of the techniques we covered so far are cosely related to printing, most of the modern websites layouts we see actually do not follow this structure anymore.

Back in the day, if we wanted to organize our sections (or the whole website) in a columnar model, we'd use HTML element `<table>` for this. But with the advent of CSS and the addition of the `<div>` element websites started to offer similar columnar layouts in what we call "tableless" design, with the use of the **display** property (covered prevriously).

The process or creating complex designs using the display proterty **as covered before can be something tedious and hard to achieve**, for many different reasons, because that would require the **creation of many additional rules** in order to make your design look like what we are aiming for.

This is why some of the concepts we are going to cover on the next few sections of this document exist. Look at those as tools that we, as webdevelopers, can use to help on the creation process of creating new and complex layouts which will be applied as a whole in the page structure.

The first tool we'll cover is then the CSS flexbox. The use of this tool consists into creating a parent (also known as the container, because it'll contain other elements) `div` element that will contain other elements while targeting this parent `div` and setting it's **display property** value to `flex`:

```css
parent_selector {
  display: flex;
  /* defines the spacing between the columns  */
  gap: value;
}
```

```html
<div>
  <div>Column 1 content</div>
  <div>Column 2 content</div>
  <div>Column 3 content</div>
</div>
```

> [!important]
> When we make use of the property `display: flex`:
>
> - It converts the **container div** into something similar to a HTML element with the `display: block` property, since the flex container will occupy the whole HTML page line with it, no matter how many elements are contained within it
> - It essentially overwrites those descendant elements display property to a diferent value, so they can be displayed on the same line

> [!tip]
> It's possible to use `display: inline-flex`, so the **conainter div** instead of taking the whole line of the HTML, it'll take just the necessary space required by their descendants.

<hr>

## Flexblox axis (`flex-direction: value`)

The normal flow of a **flex** container is usually from left to right and from top to bottom.

But there is a property, `flex-direction`, which can be used so we can control **this HTML placement flow**, in order to create any web-design layout we desire.

In essence, the `flex-direction` property is responsible into **setting** the **flex container** main-axis direction.

By default, whenever a a **container div** has the property `display` set to **flex**, the `flex-direction` property is set to **row**. It means that all the contained elements will be placed one after the other to fill the **a row** of an HTML page, even though those elements are displayed as columns. So, `flex-direction: row` sets the **flex container** main-axis horizontaly, from **left to right**, **similar to the x-axis in a graph**, while in a similar analogy, we have the **cross-axis** set perpendicularly to main-axis, going from **top to bottom**.

> [!note]
> This property assumes some different values to it, and one of the most used ones is **column**. When setting `flex-direction: column`, what we are doing is to change the main-axis to be from **top to bottom**, while the cross-axis is being set from **left to right**. For a list of all possible values of this property and how they affect the behavior of the **flex container** flow, check [this reference](https://developer.mozilla.org/en-US/docs/Web/CSS/flex-direction).

But why we need to understand what flex axis are? Well, there are many properties used with **flex containers** which behave differently based on our main-axis. One example of these properties is the `flex-basis`, which defines the dimension of a flex item along the main-axis. So if our main-axis is the horizontal one, this property will make reference to the **width** of the item, while otherwise it would reference the **height** of the flex item.

<hr>

## Flex Layout

When we are working with **flex** layouts there are two main concepts that we need to understand well:

1. **Flex container** - this is the HTML element which has the **display** property set to **flex** (`display: flex`)
1. **Flex item(s)** the child(ren) eleement(s) within the container.

There is a reason why those concepts need to be really clear: some of the **CSS flex** properties will be applied on the **flex container**, while other properties will be applied on **flex item**.

### Order (`order: value`)

This property is used to set a fixed the position of the flex item element. By default, all flex items have this value set to `0`, which means they will follow the order in where they were placed inside the HTML file.

The biggest velue for this property will be the the last one to be displayed on screen:

```css
.container {
  display: flex;
}
.col1 {
  order: 10;
}
.col2 {
  order: 1;
}
.col3 {
  order: 2;
}
.col4 {
  order: 5;
}
```

```html
<div class="container">
  <div class="col1">Column 1 content</div>
  <div class="col2">Column 2 content</div>
  <div class="col3">Column 3 content</div>
  <div class="col4">Column 4 content</div>
</div>
```

```mermaid
flowchart LR
subgraph web["Web Page"]
  flex
end
subgraph flex["Flex container"]
  col2["Column 2 content
    has order set to 1,
    so it's displayed first
  "]
  col3["Column 3 content
    has order set to 2,
    so it's displayed second
  "]
  col4["Column 4 content
    has order set to 5, so it's displayed third
    (because 5 is bigger than 3 and less than 10)
  "]
  col1["Column 1 content
    has order set to 10,
    so it's displayed lastly
  "]
end
```

### Wrap (`flex-wrap: value`)

This property is applied on the flex container and this will change the default behavior for the flex items should behave when they do not fit the width of a HTML page.

The default value for this property is `flex-wrap: nowrap` and what this does is **to hide from the page** all the **flex items which do not fit** the flexbox width.

If wish to make those flex items to move to the next line of the flex container, we should change that property to `flex-wrap: wrap` on the **flex container**.

### Justify content (`justify-content: value`)

This is another property used on the **flex container** to changes the default aligment and blank space distribution between the flex items **along the main-axis** of your flex container.

This property is set by default as `justify-content: flex-start`, but it can assume different values as specified [here](https://developer.mozilla.org/en-US/docs/Web/CSS/justify-content).

> [!note]
> As mentioned before, this property behavior changes based on the **flex container main-axis**, which means that if we change the flex-direction value this will:
>
> - Change the distribution of the blank space of the page **horizontaly** if `flex-direction` is set to `row` or `row-reverse`
> - Change the distribution of the blank space of the page **vertically** if `flex-direction` is set to `column` or `column-reverse`

### Align items (`align-items: value`)

This property does not requice much explanation if we keep the concepts of **main-axis** and **cross-axis** in mind.

The reason for this is because while **justify-content** changes the behavior of alignment and blank space of flex items alongisde the **main-axis**, **align-items** will change the same behavior OVER the **cross-axis**

> [!important]
> For this property to cause any effect on a **flex container** which has is direction defined to either `row` or `row-reverse`, we need to provide a `height` property to it as well:
>
> ```css
> .container {
>   display: flex;
>   height: value;
>   flex-direction: row | row-reverse;
>   align-items: value;
> }
> ```

### Align self (`align-self: value`)

There properties work on a similar way to the properties **align-items**with the subtle difference that this property must be used as a rule to be applied on the **flex item** instead of the parent, and so it'll change the behavior of the partiular item which this property was applied.

> [!important]
> This property won't affect flex items behavior if their parent is flex is set to something different from `nowrap`.

### Align content (`align-content: value`)

On the cases where the property `flex-wrap` of the **flex container** is set to something different from `nowrap`, we make use of the `align-content` property to change the alignment of the **flex items**.

```css
.container {
  display: flex;
  flex-wrap: wrap;
  height: value;
  flex-direction: row | row-reverse;
  align-items: value;
}
```

<hr>

## Flex Sizing

By default, as we have previously discussed, when we create a **flex container**, this is created using the horizontal diection (row) as our **main-axis** and all the flex items within it will be sized automatically.

But up to this moment we have not yet explained how the sizing method works and how we can customize this if we need to.

Flex sizing works based on a priority list (listed from the most important to the least important) - assuming the default flow:

1.  **min-width / max-width** property set for the flex item
1.  **flex-basis** property set to the flex item
1.  **width** property set for the flex item
1.  **content width** required by the flex item

    > [!important]
    > By default, the **content width** is given by the **maximum width required to display the content** of a flex item when the item is expanded, or the **minimum width required** for this display when the item is skrinked. To understand how this works, let's use as an example a flex item that displays a paragraph element with words with different lenghts.
    >
    > In this case, the **content width** represents the required width do display the **whole paragraph in a single line**. But if we skrink our container, this will then be the required width to display the largest word from this paragraph in a single line.

> [!note]
> If we opt in to change the normal flow (row) to the columnar flow (column), width on the list above will be replaced by height when the item size is being calculated
