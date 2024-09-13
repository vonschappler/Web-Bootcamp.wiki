## What is Bootstrap

**Bootstrap** is just ONE among different CSS layout systems, but it's also the most polular one used out there. Those systems is what we know as frameworks, so **Bootstrap** is a CSS fremawork.

What is important to note about those CSS frameworks is the fact those come with **pre-made** CSS files which can simply be included to any project as **pre-built** components so we can make use of those defined styles.

Bootstrap was created based on a 12-column system, built on top of **flexbox**, making easy to create resonsive layouts. This approch is named **Mobile First**.

How those Bootstrap work? Because **Bootstrap** provides a set of CSS files, we devs won't need to worry about writing any aditional CSS to use Bootstrap. But we'll need to know what are the classes defined by the framework and make use of them on our code, adding those to our elements.

> [!important]
> Keep in mind that using Bootstrap does not mean that any previous knoledge attained over other CSS concepts should be discarded or does it mean that you should not try learning other frameworks - in fact there are still many websites which are made using no frontend frameworks out there

Why then learn Bootstrap (or any frontend framework)? Well those frameworks make webdevelopment easy and faster, for the single fact that those come with pre-built components (as mentioned above), already styled in order to make websites beatiful AND responsive with less code and less work.

On the other hand, using and CSS framework have also some downsides, being one of them what we call **CSS Class Bloat**. CSS Class Bloat is the phenomena caused when we add an extensive number of different classes to a single HTML element, and this phenomena is really common when using those frameworks, which can end into an "unclean" code.

Another downside about those frameworks is related to customization, specially because it's really time consuming customizing those pre-built components in order to make them "pixel-perfect" if we desire so.

So to help into deciding when to use frameworks and when not to use them, check the table below:

| We should use frameworks                         | We should ot use frameworks                                                     |
| ------------------------------------------------ | ------------------------------------------------------------------------------- |
| Building a mobile first responsive website       | Creating simple websites                                                        |
| Creating websites quickily                       | Creating really complex layouts which require extremely positioning of elements |
| Want to provide uniformity to the overall layout |                                                                                 |

### How to use Bootstrap

The easier way to use Bootstrap on any project is by including the CDN links (references) provided on [Bootstrap documentation](https://getbootstrap.com/docs/5.0/getting-started/introduction/) on the header of our HTML files. Bootstrap provides two CDN resources:

1. **CSS** (`<link> tag`)- responsible for the styling of the components (added to the head of the HTML)
1. **JavaScript (`<script> tag`)** - responsible for the functionality of the components (added before the end of the <body> HTML element)

Even though (at this point) JavaScript was not covered it's important to note that both resources can be necessary depending on the project being developed.

<hr>

## Bootstrap Layout

We stated before that **Bootstrap** uses a 12-column system. Let's breakdown this system so we can have a better understandment on how it works:

1. The main part of this system will always be a `div` with the class `container` - and this is the starting point for any design created using **Bootstrap**
1. Inside this initial div, we need yet another `div`, but this time, with the class `row`
1. This row will contain our items, which will be distributed inside the 12-column system, formed by a set of divs, with the class `col`

The snippet below represents the simplest strcuture on how to create **Bootstrap** layouts:

```html
<div class="container">
  <div class="row">
    <!-- here we can place as many items as we need -->
    <div class="col">Some content</div>
  </div>
</div>
```

At first, this code above seems not to be doing anything, but in fact, what this code is doing is **AUTO SIZING** and **AUTO SPACING** the items inside `<div class='row'>` in order to make them adjusted to the defined witdh of the `<div class='container>'`.

In Bootstrap, the `container` class is responsive as already mentioned, but we can change the behavior of this responsiviness by adding post-fix values to the class (`container-*` - where `*` references to a screen device WHERE the container div will occupy 100% witdh of the viewport, instead of applying padding and margin to it) - check the [list of breakpoints](https://getbootstrap.com/docs/5.3/layout/breakpoints/#available-breakpoints) to learn more.

Another important concept about **Bottstrap** is column sizing. In a similar way to the `container` class, `col` can also be post-fixed with specific values to customize those items, as described on [Bootstrap documentation](https://getbootstrap.com/docs/5.3/layout/columns/) on size using `col-*` where `*` represents how many columns the item should span.

The breakpoints mentioned above can be used also to customize column sizes, so they behave differently based the breakpoints by making use of the composode class `col-x-y`, where `x` references the breakoint and `y` the column span of the item.

> [!note]
> Keep in minda that it's possible to define as many classes as necessary to cover different sizes for different breakpoints for a single div.

### Working with **spacing**

One of the most important aspects of any design is **spacing**. Spacing is defined by both the **margin**, **padding** and **gap** properties applied to elements.

On **Bootstrap** those are defined by utitility classes as described [here](https://getbootstrap.com/docs/5.3/utilities/spacing/#margin-and-padding).

<hr>

## Bootstrap Components

Bootstrap offers various pre-built components for us dev use on our projects. Those include things like, buttons, cards, carousels, tables amond many others. All those componens will come with their default **Boostrap** layout and color scheme, which can be customizable as stated on [Bootstrap documentation](https://getbootstrap.com/docs/5.3/getting-started/introduction/).

For the majority of those compontents, **Bootstrap** documentation will provide an example from which we can simply grap from their website and simply copy and paste into our projects, and then apply / change the classes provided to customize them as we desire.

> [!tip]
> Bootstrap offers support to color mode and setting the color mode on the website and its components is done by adding the properity `data-bs-theme="dark"` to the HTML tag of the website.
