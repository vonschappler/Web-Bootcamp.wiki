## The Cascade Specificity and Inheritance

We already discussed previously that CSS stands for **Cascading Style Sheet**. One thing that we have not yet detailed is: **Why cascading?**

To anwser this, we need to consider a scenario in where we have **CSS conflicting rules**. This kind of scenario happens when we write our CSS that we have different CSS rules, which declare the same property with different values, while those rules target target the same element:

```css
p {
  color: red;
}

.green-p {
  color: green;
}
```

```html
<p>Some text</p>
<p class="green-p">Some more text</p>
```

On the example above, there must be a way to determine the final styled which will be applied to each paragraph, and this way of dictating which will be the final style is determinated by a set of conditions, considering the **cascade** definition (ordered by from the least important to the most important on the cascade):

1. The **position of the CSS rule** in our CSS declaration:
   The **lower positioned** rule in our CSS styles declaration will take priority over **the ones declared before it**.
1. The **level of specificity of a CSS rule**:
   A CSS rule can have different levels of specificity: **element specificity**, **class specificity**, **attribute specificty** and **id specificity**.

   In this case, **id specificity** has priority over the **attribute specificty**, that has priority over the **class specificty**, finally which has priority over **element specificity**

1. The **type of CSS rule**:
   As we already know, HTML elements can have styles applied in three different ways: by **external** files, using the `<style>` tag, creating **internal** styling or using the `style` attribute on the opening taf of the element, using the **inline** styling.

   When we analize this case, all **inline styles** will have prority over and **internal** styles which by the way will have priority over any **external** styles.

1. The **importance of a CSS rule**:
   We can declare some CSS rules as high level of importance by addin the key word `!important` at the end of the rule.

   So, adding this to any CSS rule will always overwrite any previous style, ignoring all the other rules mentioned above

<hr>

## Combining CSS Selectors

Some times, as developers, we may need to style different parts of our webiste. We already know how to target specific elements using the selectors.

But only knowing this can not come handy, and the reason why this is not as handyful at all it's simply because we want to have our code clean.

With the knowledge that we have up to this moment, the way we could achieve complex styling to our website **would be by creating lots of different classes or ids into our HTML file**, and that can make our code to get cluttered really fast.

In order to prevent this cluttering while still being specific while targetting HTML elements to style, we can combine those selectors, either by:

### Group (selector1, selector2, ..., selectorN)

We can group multiple selectors separating them with `,` when declaring a CSS rule, like shown below:

```css
selector1,
selector2,
selector3 {
  property: value;
}
```

By doing this, the rule declared will be applied to all the elements that match the grouped selectors (elements, classes, ids, etc).

### Direct Child (parent_selector > child_selector)

This is used when we want to target all direct children of the given `parent_selector`

```css
parent > child {
  property: value;
}
```

By doing this we are targeting all **direct children** of **parent**.

> [!tip]
> Given the HTML code below, the direct children of the `<ul>` element are the `<li>` elements, while `ul` is the only direct child of `div`:
>
> ```html
> <div>
>   <ul>
>     <li>Item 1</li>
>     <li>Item 2</li>
>     <li>Item 3</li>
>   </ul>
> </div>
> ```

### Descendant (ancestor descendant)

Similary to the **Direct Child**, this combination is used to tarted internal elements (`descendant`) inside the `ancestor`. The difference between the **descendant combination** will target all the elements that match with `descendant`, no matter how deeply nested they are in HTML code structure.

```css
ancestor descendant {
  property: value;
}
```

By using this, we are targeting all the elements that match `descendant` as long as they are nested inside `ancestor`.

### Chain (selector1selector2...selectorN)

This kind of combination allows us to select HTML elements that match ALL the selectors used at the same time.

```css
selector1selector2 {
  property: value;
}
```

By doing this, as long as a given element satisfies both selections, the styles will be applied to it.

> [!important]
> When using the **chaing selector** it's important to notice that element tags should always come at the begin of the chain, because:
>
> - `h1#title` means look for an `h1` which also has the id of `title`
> - `#titleh1` means look for any element that has the id of `titleh1`
>   So, to prevent this confusion, element tags are always declared at the begin of the **chain selector**

There are a lot of other selectors out there, like for example the `~`, `+`, `||` and other, which are detailed on [MDN docs](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_selectors).

> [!tip]
> It is possible to create even more complex combinations of selectors, by making combinations of combined selectors. For example, the code below is selecting all direct childen of `parent`, as long as they can also be selected by `selector1` and `selector2` at the same time:
>
> ```css
> parent > selector1selector2 {
>   property: value;
> }
> ```

> [!note]
> Keep note that multiple combinations can be done and that was just an example on how to create combinations of combined selectors!.

<hr>

## CSS positioning

Positioning elements on an HTML site comes handy and necessary when we desire to place elements into some specific placement on our website. There are four values of positioning on CSS: **relative**, **absolute**, **fixed** and **static**. It's also possible to position elements into different layers by using the `z-index` property.

### Static Positioning

This is the normal flow of an HTML site. When we add content / elements to our HTML code, those elements are placed automatically relatively one to the other, generaly placed as lines, where each line is a new element.

Because this is the default behavior of HTML, there is no need to declare this value inside a _CSS rule_.

### Relative Positioning (`position: relative`)

This makes reference to position of the element, when compared relatively to the default (static) position of the element.

### Absolute Positioning (`position: absolute`)

This creates a posiotioning relative to the **nearest positioned ancestor** or to the **top left corner of a website** if there are **no positioned ancestors**.

What does it mean? to explain what this means lets assume the code below:

```css
.one {
  /* relative to the corner of the page, because there are no ancestor of .one */
  position: absolute;
  width: 100px;
  height: 100px;
  top: 50px;
  left: 50px;
  background: red;
}

.two {
  /* position relative to .one, because .two is descendant of .one and .one has being previouly positioned */
  position: absolute;
  width: 50px;
  height: 50px;
  top: 25px;
  left: 25px;
  background: blue;
}
```

```html
<div class="one">
  <div class="two"></div>
</div>
```

### Fixed Positioning (`position: fixed`)

This positioning will always place the element related to the **top left corner** of the **browser**.

> [!tip]
> When using positioning on CSS, we may need use the properties `top`, `bottom`, `left` and `right`, so we can set the new origin coordinates of our element, based on the positioning method, like for example:
>
> ```css
> p {
>   position: relative;
>   top: 20px;
>   left: 15px;
> }
> ```
>
> which moves the `p` elements on our file **20px away** from the top and **15px away** from the left **of their original position**.

### "Layers" positioning (`z-index: value`):

This method of positioning determines which element goes on top of each other into de `z axis` of a website.

The z-axis of a website is merely an "immaginary" axis that goes from outside the screen to the user of the website.

Bigger z-index values will place elements to top of eachother while smaller z-index values will place elements to the bottom of each other, just like if we were placing sheets of paper on the top of another.

> [!important]
>
> - All HTML elements are placed at `z-index: 0` and we can just use this property on elements targeted by rules that have the property position set.
> - When we set the positioning of an element as absolute, this takes this object away from the orinigial HTML flow, on all "directions" (this includes the immaginary z-axis) and place that on the top of everything else.
> - If we consider the box model discussed before, the postion property can be taken as another property of this model, and this is the most external layer of the box

```mermaid
flowchart LR
subgraph a["CSS Box model"]
  position
end
subgraph position["Position"]
  direction LR
  desc_position(["Makes use fo the postion property on CSS
    to set the top, right, botton and left values
    that determine the positioning of
    an HTML element
  "])
  margin
end
subgraph margin["Margin"]
  direction LR
  desc_margin(["Represents the external
    margin of the element, using the
    HTML document extremeties
    and nearby elements as reference
  "])
  border
end
subgraph border["Border"]
  direction LR
  desc_border(["Represents the border
    line that encloses an HTML element
  "])
  padding
end
subgraph padding["Padding"]
  direction LR
  desc_padding(["Represents the internal
    margin, using the border extremeties
    as reference
  "])
  element
end
subgraph element["HTML element"]
  direction LR
  desc_element(["HTML element with
    defined width and height properties
    with some content (text, image, etc.)
  "])
  element["HTML element
    pre-defined width
    and height
  "]
end
```
