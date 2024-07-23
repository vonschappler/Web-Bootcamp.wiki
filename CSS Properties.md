## CSS colors

Even though we have already use some CSS rules, it's time to get a bit deeper into some of the most important and most used properties: the colors.

We already saw previously how to customize the properties `background` and `color` which are responsible, respectively to setting up the **background color** and/or the the **text color** of **HTML elements** using what we call **named colors** (red, green, blue, etc.).

There are many named colors out there to be used, and we can get a full listing of those colors, by checking on [MDN docs](https://developer.mozilla.org/en-US/docs/Web/CSS/named-color).

Even though tere are plenty of named colors, we, as developers, may want to use some **unique** color on our websites. A good resource, for color scheme / color palletes for websites is [Color Hunt](https://colorhunt.co).

In most of the cases, those unique colors won't be named, but they'll be associated to a set of letters and numbers which represent the color **Hexadecimal code representation** for itm in the format `#RRGGBBAA` or `#RRGGBB` if we don't specify the opacity.

Another way of representing colors is by using the **RGB fractional code representation**. This representation is mainly formed by three values, that start on 0 and goes to 255 for the three base colors, **red**, **green** and **blue** in the format `rgba(rrr, ggg, bbb, aaa)` or `rgb(rrr, ggg, bbb)` if we don't specify the opacity value.

```mermaid
flowchart LR
subgraph hexa["Hexadecimal Code model with transparency"]
  direction LR
  aa[#]
  ha_red
  ha_green
  ha_blue
  ha_trans
end
subgraph rgba["RGB Code model with transparency"]
  direction LR
  ba["rgba("]
  ra_red
  ra_green
  ra_blue
  ra_trans
  ca[")"]
end
subgraph hex["Hexadecimal Code model"]
  direction LR
  a[#]
  h_red
  h_green
  h_blue
end
subgraph rgb["RGB Code model"]
  direction LR
  b["rgb("]
  r_red
  r_green
  r_blue
  c[")"]
end
subgraph ha_red[Red]
  ha_a[0 to FF]
end
subgraph ha_green[Green]
  ha_b[0 to FF]
end
subgraph ha_blue[Blue]
  ha_c[0 to FF]
end
subgraph ha_trans[Alpha/Trasparency]
  ha_d[0 to FF]
end
subgraph ra_red[Red]
  ra_a["0 to 255
  (integer)"]
end
subgraph ra_green[Green]
  ra_b["0 to 255
  (integer)"]
end
subgraph ra_blue[Blue]
  ra_c["0 to 255
  (integer)"]
end
subgraph ra_trans[Alpha/Trasparency]
  ra_d["0 to 1
  (decimal)" ]
end
subgraph h_red[Red]
  h_a[0 to FF]
end
subgraph h_green[Green]
  h_b[0 to FF]
end
subgraph h_blue[Blue]
  h_c[0 to FF]
end
subgraph r_red[Red]
  r_a["0 to 255
  (integer)"]
end
subgraph r_green[Green]
  r_b["0 to 255
  (integer)"]
end
subgraph r_blue[Blue]
  r_c["0 to 255
  (integer)"]
end
aa---ha_a
ha_a---ha_b
ha_b---ha_c
ha_c---ha_d
ba---ra_a
ra_a--","---ra_b
ra_b--","---ra_c
ra_c--","---ra_d
ra_d---ca
a---h_a
h_a---h_b
h_b---h_c
b---r_a
r_a--","---r_b
r_b--","---r_c
r_c-----c
```

> [!tip]
>
> The transparency value of a color is not required to be declared on the color code. If no opacity is declared, the color will be displayed with 100% opacity, being fully opaque.

In code, this can be done as shown below:

```css
h1 {
  background-color: #123ff688;
  color: rgb(125, 10, 45);
}
p {
  background-color: rgba(10, 34, 255, 0.2);
  color: #16b2ab;
}
```

<hr>

## Font Properties

We can use some CSS font properties to customize our text even more than just changing the color of it. Some of the most common and used properties are **font-weight**, **font-size** and the **font-family**.

The way we use those properies on our CSS code is similar the the way used with colors:

```css
p {
  font-weight: bold;
  font-size: 20px;
  font-family: sans-serif;
}
```

### Font-size:

The font-size property is the property responsible for declaring the size of a given text. When using the font

When using the **font-size** property, it's required to provide not only the numerical value but also the base unity of reference to this value.

To understand more about these measures, check the diagram below:

```mermaid
flowchart LR
subgraph pixel["Pixel (px)"]
  direction LR
  a[1px] --- b[1/96th of an inch] --- c["the equivalent of a square
of 0.26mm in height per
0.26mm in width"]
end
subgraph point["Point (pt)"]
  direction LR
  d[1pt] --- e[1/72nd of an inch] --- f["the equivalent of a square
of 0.35mm in height per
0.35mm in width"]
end
subgraph em["Relative to M (em)"]
  direction LR
  g[1em] --- i["the equivalent 100% of the width of the letter <em>M</em> relative to the font-size
defined on the parent element which the text is contained"]
end
subgraph rem["Root-Relative to M (rem)"]
  direction LR
  j[1rem] --- l["the equivalent 100% of the width of the letter <em>M</em> relative to the font-size
defined on the root of the website"]
end
```

> [!important]
>
> 1. On both **em** and **rem** units the reference to **M**, comes originally from typography history. Usually the leter **M** is the largest one on any typography, and so this was selected as the reference for this measurement
> 1. Browsers usually have their default **font-size** set to 16px, so `1rem = 16px`, `2rem = 32px` and so on, as long as no other size was defined for the root of the page with other css rules.
> 1. Because `em` has relation with the parent element where a text is contained, if we define that in a **HTML** that the font size for an ordered list should be **20px** and the items from that list to be **2rem**, then the final size of the text for the list items will be **40px**.
> 1. Using **rem** over **em** id advised, for the simple fact that **rem** is more consistent than **em** when it comes to "relativity** - **em** values change if we change the parent font-size, while **rem\*\* values will change only if we change the font-size over the root (`<html>`) element.
>
> ```css
> html {
>   font-size: 20px;
> }
> h1 {
>   /* adjusts the font-size of h1 to 2x20px = 40px, because the root html element has the font size of 12px*/
>   font-size: 2rem;
> }
> ol {
>   font-size: 15px;
>   li {
>     /*adjusts the font-size of list items to inside ordered lists to 1.5x15px = 22.5px because the parent element has the font size of 15px*/
>     font-size: 1.5em;
>   }
> }
> ```
>
> 5. Just like the colors, we can specify named values for font sizes

### Font-weight:

The **font-weight** property is responsible to set up the boldiness of the text.

```mermaid
flowchart LR
subgraph a["Ways of using font-weight"]
  keywords["Using keywords:
    font-weight: normal
    font-weight: bold
    font-weight: light
    font-weight: extra-bold
  "]
  relative["Relative to parent:
    font-weight: lighter
    font-weight: bolder
  "]
  number["Using a number value (100-900):
    font-weight: 100
    font-weight: 250
    font-weight: 600
    font-weight: 900
  "]
end
```

> [!tip]
>
> - On the diagram above, when using numbers to specify the font-weight, 100 is the lightest value and 900 the thickest one. Usually those values are given by steps of 50: **100, 150, 200, 250, ... 850, 900**
> - When using relative values **lighter** and **bolder** in font-weight, this means that we are reducing the weight value by **100** (lighter) or increating that weight by **100** (bolder)

### Font-family:

This is the property used to define the typeface used on a give **CSS selector**.

When using this property, we need to keep in mind that most of the times the person who's visiting the website may not have the specified typeface we are using, and so, because of this, we add a "falloff" font, usualy decribed by generic font to be used like in the example below.

```css
p {
  font-family: Arial, sans-serif;
}
h1 {
  font-family: 'Times New Roman', serif;
}
```

What the generif fonts in the code above really mean? Well, there are two main types of typeface: **sans-serif** and **serif**.

**Sans-serif typefaces** are fonts where all the **edges are regular** of the letters , like corners of a square.

**Serif typefaces** are fonts in which the fonts the edges of the letters have some sort of "decoration".

To understand more about this, it's possible to read this [small article](https://www.adobe.com/creativecloud/design/discover/serif-vs-sans-serif.html) taken from Adobe website.

There is still another way of changing the typeface of a given website, based on custom fonts. One of the best resources to free typefaces is [Google Fonts](https://fonts.google.com).

When using this specific resource to set up the font face of a website, a few steps are required:

1. Select the font we want to choose, by clicking on the desired style.
1. That will redirect us to a page with a button `Get Font`, which we need to click as the next step
1. Clicking on this button that will again redirect us to yet another page, where we have two buttons: `Get embed code` and `Download`, the advised way of using this is by getting selecting the option `Get embed code`
1. This will then provide us with two bits of code, one to be places inside the **head of our HTML file** and the other to be added to your style html element or to our css file.

Assuming that we ae working with an external CSS styling, our files should look like the ones below:

```css
/* file style.css */
.kanit-thin {
  font-family: 'Kanit', sans-serif;
  font-weight: 100;
  font-style: normal;
}

.kanit-extralight {
  font-family: 'Kanit', sans-serif;
  font-weight: 200;
  font-style: normal;
}

.kanit-light {
  font-family: 'Kanit', sans-serif;
  font-weight: 300;
  font-style: normal;
}

.kanit-regular {
  font-family: 'Kanit', sans-serif;
  font-weight: 400;
  font-style: normal;
}

.kanit-medium {
  font-family: 'Kanit', sans-serif;
  font-weight: 500;
  font-style: normal;
}

.kanit-semibold {
  font-family: 'Kanit', sans-serif;
  font-weight: 600;
  font-style: normal;
}

.kanit-bold {
  font-family: 'Kanit', sans-serif;
  font-weight: 700;
  font-style: normal;
}

.kanit-extrabold {
  font-family: 'Kanit', sans-serif;
  font-weight: 800;
  font-style: normal;
}

.kanit-black {
  font-family: 'Kanit', sans-serif;
  font-weight: 900;
  font-style: normal;
}

.kanit-thin-italic {
  font-family: 'Kanit', sans-serif;
  font-weight: 100;
  font-style: italic;
}

.kanit-extralight-italic {
  font-family: 'Kanit', sans-serif;
  font-weight: 200;
  font-style: italic;
}

.kanit-light-italic {
  font-family: 'Kanit', sans-serif;
  font-weight: 300;
  font-style: italic;
}

.kanit-regular-italic {
  font-family: 'Kanit', sans-serif;
  font-weight: 400;
  font-style: italic;
}

.kanit-medium-italic {
  font-family: 'Kanit', sans-serif;
  font-weight: 500;
  font-style: italic;
}

.kanit-semibold-italic {
  font-family: 'Kanit', sans-serif;
  font-weight: 600;
  font-style: italic;
}

.kanit-bold-italic {
  font-family: 'Kanit', sans-serif;
  font-weight: 700;
  font-style: italic;
}

.kanit-extrabold-italic {
  font-family: 'Kanit', sans-serif;
  font-weight: 800;
  font-style: italic;
}

.kanit-black-italic {
  font-family: 'Kanit', sans-serif;
  font-weight: 900;
  font-style: italic;
}
```

```html
<!-- file index.hmtl -->
<html>
  <head>
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=Kanit:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap"
      rel="stylesheet"
    />
    <link rel="stylesheet" href="./style.css" />
    <title>Document</title>
  </head>
  <body></body>
</html>
```

<hr>

## Text Alignment

The **text-align** property allows us to control the horizontal alignment of a text in our **HTML file**.

This is used by simply making use of a keyword that specifies the horionzal alignment after the property, like shown below, as the rule of a given selector:

```css
h1 {
  text-align: right;
}
h2 {
  text-align: center;
}
p {
  text-align: end;
}
```

<hr>

## Inspecting CSS

Sometimes, when working with CSS, it's important to understand how our **CSS rules** is affecting our **HTML site**.

One of the bets waus of doin that is by using the developer tools that most internet browsers provide.

One of the most used developer tools is the one bundled with **Google Chrome browser**. These tools not only offer the option for us to inspect the **HTML code** of an opened website, but among other functionalities, we can use that to instect, change and test **CSS rules**. These tools can be accessed either by **Google Chrome** menu or by using the shortcut keys (default to the key `Ctrl + Shift + I` or `F12`).

That will open up a window, side-by-side the website we desire to inspect, showing both the **HTML code of the site** and the **CSS styles** applied.

From there we can:

- Select specific elements to inspect CSS rules for a given HTML element
- Change some CSS styles for testing purpose
- Check some in-depth CSS properties by switching between the various tabs given to the CSS part of the **developer tools** (Styles, Computed, Layout, etc.), among many other things.

Here we won't be detailing or explaning more about those tools - specially because there are so many functionalities and it would be impossible to cover all of them, but we want to point out the fact that those tools are of good help when working with HTML and CSS.

Working with these tools is a great way to **debug** the **HTML** and **CSS** code written, and it's up to the developer to try out the functionalities and play around with them to understand how these tools work.

> [!important]
> It's important to notice that even though we can change CSS rules using the developer tools, this does not affect the files. All we are doing here is a "local" change that will be previewed live and will be undone after we refresh the while website.

<hr>

## CSS Box Model

Effectively, when working with HMTL and CSS, each HTML element is an **invisble box** that contains some content to be rendered on the page.

We already saw it's possible to change the dimensions of the box, by using the properties **width** and **height** but, alongside these properties, there are some other properties which are important to understand when working with **CSS Box Model**. Those properties are **margin**, **border** and **padding**.

```mermaid
flowchart LR
subgraph a["CSS Box model"]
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

### Margin:

The **margin** property makes reference to the space in between elements inside an **HTML page**.

```css
selector {
  /* applies the same margin on all directions  */
  margin: value;
}

selector {
  /* applies a different margin on top-bottom from left-right */
  margin: value1 value2;
}

selector {
  margin: margin_top margin_right_left margin_bottom;
}

selector {
  /* applies a different margin on top, right, bottom and left*/
  margin: margin_top margin_right margin_bottom margin_left;
}
```

### Border:

As discussed above, the **border** of an **HTML element** is the **line that encloses** an specific element.

The border property can be used in many ways, but the most common usage of this property is described below:

```css
selector {
  boder: border_thickness border_style border_color;
}
```

In practice, we can add borders to to any CSS selector, as we can also further customize a border if we consider that the fact that a square have 4 sides.

The snippet of code below, displays how we can create a border and further customize it:

```css
p {
  /* creates the border base style */
  border: 5px solid black;
  /* extra border definitions always come AFTER we create the border base styles*/
  border-top: 3px;
  border-right: 10px dashed;
  border-bottom: red;
  border-left: 1px yellow;
}
```

> [!important]
>
> 1. Changing the border property of an element does not change the orignal height and width of the given element surrounded by this border
> 2. There is a short-hand way to create diffent border thickness using the `border-width` property:
>
> ```css
> selector {
>   border: border_thickness border_style border_color;
>   border-width: border_top_thickness border_right_thickness
>     border_bottom_thickness border_left_thickness;
> }
> ```
>
> 3. It's possible to use the rule `border-width`, using two values instead of 4. When unsing two values, the **first** value will define the thickness of the **top** and **bottom border** while the **second** value will define _left_ and **right border thickness**

### Padding:

Padding is the name given to the space between the content displayed by the element and the border that surrounds the element.

> [!important]
> When we make use of the padding property, this property **changes** the size of the box that contains our **HTML element** because it pushes the border away from the content of the element, while **still maintaining the original size** of the element

Similary to the other properties discussed before (margin and border), padding can also be used in many ways, but the generic use of this property is done by simply specifing the value, as shown below:

```css
selector {
  /* applies the same padding on all directions  */
  padding: value;
}

selector {
  /* applies a different padding on top-bottom from left-right */
  padding: value1 value2;
}

selector {
  padding: padding_top padding_right_left padding_bottom;
}

selector {
  /* applies a different padding on top, right, bottom and left*/
  padding: padding_top padding_right padding_bottom padding_left;
}
```

<hr>

## The content division element (div):

We already know that each HTML element is contained inside a box, as discussed previously, when we started talking about the **box model**.

But what if we wish to "group" different elements into a particular way? This is where the HTML tag `<div>` comes handy.

**Divs** are used in HTML files so we can create groups of different elements by enclosing them inside a box - usually known as a container, since this **div** contains other **HTML elements**.

> [!important]
> Divs itself are invisible elements and won't be displayed on the **HTML website** unless they **contain some content** or **have any CSS styling applied to them**.

```mermaid
flowchart TB
subgraph site["HTML page"]
  subgraph div1["Content division 1  &lt;div&gt;"]
    content1
  end
  subgraph div2["Content division 2 &lt;div&gt;"]
    content2
  end
end
subgraph content1[div content]
  direction LR
  a["HTML element 1"]
  b["HTML element 2"]
  c["HTML element 3"]
end
subgraph content2[div content]
  direction LR
  d["HTML element 1"]
  e["HTML element 2"]
  f["HTML element 3"]
end
```

```html
<!-- this is also known as a container, because it contains / groups the elements inside it into a box-->
<div>
  <h1>I am a heading inside a div</h1>
  <p>I am a paragraph inside the same div as the heading above</p>
</div>
```
