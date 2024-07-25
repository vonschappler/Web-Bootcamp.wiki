## CSS Display

When we started working with positioning HTML elements using our CSS rules, what were were doing in fact was already starting the process of the layout creation of a website.

All HTML elements have this **display property pre-set to some value**. We have already seen that if you add a `h2` right below a `h1`, those will be **displayed one below the other**, meaning that the **box-model** for those elements is created in a way that they should take the **full width** of a webpage, because of the pre-defined value to the display property these two elements have.

Ther are other CSS properties which also are related to this subject, and one of them is the `display` property. There are many different values for the display porperty, but we are going to focus on: `inline`, `block`, `inline-block` and `none` values.

### Inline (`display: inline`)

This porperty makes the box model an HTML element to **take as much width as necessary** to **fit** the content inside the box model, ignoring the width of the webpage, by **stacking those elements side-by-side until the width of the page is full of elements**.

Some HTML elements, like the `<span>` element already have their display property set to inline.

> [!tip]
> Think about `inline` as "the next HTML element should be `in` the same `line` (`inline`) as the previous elment with the `display: inline` property"

One **important** thing to mention about this display value, is that when an element has set to be displayed inline, **we can't adjust the properties `width` and `height` for this element**, like we've doing so far in previous sections, because as we mentioned before, the inline property **FITS** the box-model to the content on it.

### Block (`display: block`)

This is the **default** value to most of the HTML elements when it comes to the display property. This property essentialy means that the **element will be contained** into a box that will be inside a **"block" that takes the full width of a webpage**.

This also means that when we have multiple elements, they'll go one below the other, following the normal HTML flow.

### Inline-block (`display: inline-block`)

We can take this **as the mid-term in between `inline` and `block`**. This means what when you use the `inline-block` value to the display property, we can **create blocks that can stay on the same line**, while also being able to **define a specific `height` and `width`** values to this element.

### None (`display: none`)

This value for the property makes the element totally disapear from the website.

<hr>

## CSS Float

We can think as web as an extention for printing. In newpapers and maganizes, it's common to see text displayed around images, so one of they uses for the float property allows us to wrap text around one image.

But how to we use this float property? This can be shown on the snippets of code below:

```css
.img-one {
  float: left;
  margin-right: 10px;
  width: 150px;
  height: 100px;
  background-color: red;
}
.img-two {
  float: right;
  margin: 10px;
  width: 150px;
  height: 100px;
  background-color: blue;
}
```

```html
<div>
  <div class="img-one"></div>
  <p>
    Lorem ipsum dolor sit, amet consectetur adipisicing elit. Aliquid ut
    doloremque voluptatum ullam facere sed quia, dignissimos ducimus expedita
    modi sit dicta exercitationem soluta ipsa natus numquam magni ipsam? Cum
    voluptatum quas, animi accusantium architecto adipisci aspernatur tenetur
    officiis iusto cumque, aliquid soluta aut impedit corporis officia natus sit
    beatae doloremque libero. Minima alias optio commodi aperiam quibusdam odit
    libero illum sunt aspernatur, minus dolorum eveniet eos numquam reiciendis
    at delectus perspiciatis nulla doloribus molestiae assumenda, cupiditate
    voluptatem dolor impedit. Temporibus harum, quisquam ullam voluptates non
    eaque? Nobis non similique vitae! Iure, repellat minus amet expedita
    temporibus vel eius necessitatibus!
  </p>
</div>
<hr />
<div>
  <div class="img-two"></div>
  <p>
    Lorem ipsum dolor sit, amet consectetur adipisicing elit. Aliquid ut
    doloremque voluptatum ullam facere sed quia, dignissimos ducimus expedita
    modi sit dicta exercitationem soluta ipsa natus numquam magni ipsam? Cum
    voluptatum quas, animi accusantium architecto adipisci aspernatur tenetur
    officiis iusto cumque, aliquid soluta aut impedit corporis officia natus sit
    beatae doloremque libero. Minima alias optio commodi aperiam quibusdam odit
    libero illum sunt aspernatur, minus dolorum eveniet eos numquam reiciendis
    at delectus perspiciatis nulla doloribus molestiae assumenda, cupiditate
    voluptatem dolor impedit. Temporibus harum, quisquam ullam voluptates non
    eaque? Nobis non similique vitae! Iure, repellat minus amet expedita
    temporibus vel eius necessitatibus!
  </p>
</div>
```

> [!important]
>
> - We always use **float left** with **margin right**, to give some space between the floated element and the content which will wrap around it, on the same that we always use **float right** with **margin left**
> - The content that will be wraped always comes after on the HTML file **AFTER** the content with a defined **float property**
> - The float property can take different values other than `left` and `right` as detailed on the [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/float)
> - Because float "takes" the floated element away from the normal HTML flow, if want to make other elements to go back into the flow, we can make use of the property `clear`, which accepts the values specified [here](https://developer.mozilla.org/en-US/docs/Web/CSS/clear), over the element that we want to push back to the HTML flow.

<hr>

## How to Create Responsive Websites

One of the most important topics on webdeisng is thining about the whole set of different screens / devices in which a website can be displayed at.

If we desire that our website looks good on any screen / device, we need to think about responsiviness of our our website, so the HTML elements are displayed differently on different screen sizes.

There many ways in which we can achieve creating resposnsive websites:

### Using Media Queries (`@media (condition)`)

Media queries are CSS rules created to change the styles of elements when the `condition` is satisfied.

Inside `@media` block we can then re-create our selectors, which will then overwrite the previous styling to the new style set to those selectors when the condition is satisfied.

```css
@media (max-width: 600px) {
  /*CSS rules that will be used the the view screen width is equal or lower to 600px*/
}
```

The code above, examplefies how we could make use of the **media query** to create custom styles for **screens** which are **less than** 600px large.

This condition is commonly named **breakpoint** since this defines limits in which our normal CSS would "break" and be replaced to the CSS rules declared inside the `@media` block.

### Using CSS Grids or Flexboxes

CSS Grid ans flexboxes are used largely out in the web, because of their flexbility when creating complex designs.

Those topics will be covered in a later moment, due to their complexicity at the current point of our CSS knowledge.

What is important that grids and flexboxes are created using the `display` property to be set to either `grid` or `flex`.

### Using External libraries

External libaries are also called as **frameworks**. Those makes relation to code created by other people what we need to **bring into** our code in order to use.

There are many External libraries out there used to customize websites. One of the most common used libraries is the **Bootstrap** library.

Essentially, what those libaries do is to have a set of **pre-defined** classes which we can use on our code, with some sort of pre-definitions, which we can either use as they are or customize it further while using our own css styles to overwrite properties sich as colors, and others.

> [!tip]
> Some of those libraries also provides what we call "pre-built" components which can be used on our design, without creating a whole set of rules if we desire to make profit of certain groups of elements on our websites.

<hr>

## Media Queries

As stated before, media queries is one of the way in which we can customize our CSS based on the screen size view.

We also already provided a code snippet on how to make use media queries, but now it's time to understand media queries a bit better.

Essentialy media queries are used to overwrite the CSS rules that are already declared with new ones, based on what we call `breakpoints` which define the size of the screen.

Different device types have different breakpoints, and to learn more about those breakpoint sizes check [this small article](https://www.browserstack.com/guide/responsive-design-breakpoints).

If we check the [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_media_queries/Using_media_queries), we can see that are many types of media, as there many ways in which we can use media queries on our code.

What is important about media queries is that if we have different breakpoints we want to target, a new `@media` needs to be declared to that breakpoint.

```css
@media (condition_1: screen_size_1) {
  selector {
    property: value_1;
  }
}

@media (condition_2: screen_size_2) {
  selector {
    property: value_2;
  }
}
```

By the **MDN Docs** we can combine media queries, which can make our code simpler, while creating complex media query declaration and even using special words, such as `and` (to test multiple conditions at the same time - so the style defined will be applied **ONLY** if both conditions are satisfied); `or` (to test by one or the other condition, in order to apply some styling); `not` (to negate a condition); and many others, as displayed below:

```css
@media (condition_1: screen_size_1) and (condition_2: screen_size_2) {
  selector {
    property: value_1;
  }
}

@media not (condition_3: screen_size_3) {
  selector {
    property: value_3;
  }
}

@media (screen_size_4 <= width <= screen_size_5) {
  selector {
    property: value_4;
  }
}
```

> [!important]
>
> - Using `max-width` on media queries mean that the breack point **should match** all screens that are **equal or below** that breakpoint value
>   Using `min-width` on media queries mean that the breack point **should match** all screens that are **equal or above** that breakpoint value
