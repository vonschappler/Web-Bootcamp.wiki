## Why do we need CSS?

The term CSS stands for **Cascading Style Sheets** - in which we can make a simple analogy to this as a waterfall. The reason to make this analogy as that, as the name says, the styles defined on those files will cascade from to top level to the bottom level of specificty (more about this later).

What we need to keep in mind is that these styles are written in a language named **Style Sheet** which allows us tell how our website should look like.

Another important thing to consider is that CSS is not the only style sheet language - from which we can use `Sass` and `Less`, among many others as examples, but we are going to focus on CSS.

### The history of CSS

At the begin, websites were just made using HTML. Webdevelopers started to think how it would be possible for them to customize their websites, so those could be both unique and have a better reflection of what they were created to.

It was then when **W3C** released a new version of HTML, the **HTML3.2** version. With this version of HTML, new HTML tags were introduced into the language, making it possible to provide some **styling** to the websites.

These tags though started to **become a problem**. As discussed before HTML files should represent the contents of the website, and those styling tags added to HTML on HTML3.2 started to create larger HTML files with lots of cluttered tags.

It was when 1996, W3C defined a new resolution for websites, in which we have the origin of the **CSS**, providing us an way of "attaching" styles to the HTML code, while also preserving what we call **separation of concerns**, which simply stands for - in this case - separating the content from the style given to it.

And so, since then, webdevelopers use this resolution to customize HTML websites.

<hr>

## Adding CSS

Up to this date (and notice that I'm using this here because what we are going to describe above may change with time), there are three different ways of adding CSS to an HTML website:

### Inline

This consists into making use of a global attribute `style` inside our HTML elements, just like shown below:

```mermaid
flowchart LR
subgraph html_file.html
  element
  void
end
subgraph element[HTML element]
  direction LR
  a["#lt;tagname sytle='css_code'>"]---b[content]--- c["#lt;/tagname>"]
end
subgraph void[Void HTML element]
  d[#lt;tagname style='css_code' />]
end
```

This way of adding CSS is though not the recommended way of adding CSS styles to any website. Inline CSS is used preferentially in one of the situations below:

- Adding styles to a single element on the HTML file
- Specific sections of the page
- Testing purposes

```html
<!-- example of inline CSS -->
<p style="background:blue">This is a paragraph</p>
```

### Internal

This consists into making use of the `<style>` HTML tag inside our HTML file as a way to incorporate the CSS code on your HTML:

```mermaid
flowchart LR
subgraph html_file.html
  direction LR
  a["#lt;style>"]---b[css_code]--- c["#lt;/style>"]
end
```

This is useful when we want to apply the styles to **ANYWHERE in a single** HTML file, since the code is written **directly on the HTML file**. This styling method is requires an additional bit of code (when compared to the inline styling), that we call **css selector**. When using a selector, this means that **all** the HTML elements that **match the selector** will have the defined **css style applied to it**.

> ![tip]
>
> This way of styling is not recommended to be used in **multi-page websites**!

The way that we use **internal css styles** is shown in the code below:

```html
<!-- use example of internal CSS -->
<html>
  <head>
    <style>
      h3 {
        background: red;
      }
    </style>
  </head>
</html>
```

### External

This consists into making use of the `<link>` HTML tag to incorporate a reference to a external file that contains our CSS code:

```mermaid
flowchart LR
subgraph css_file.css
  css[css_code]
end
subgraph html_file.html
  element
end
subgraph element[HTML code]
  direction LR
  a["#lt;link href='css_file.css' rel='stylesheet'/>"]
end
css--->element
```

The way in which we use this styling method consists into having two files, as shown below:

```html
<!-- index.html file -->
<html>
  <head>
    <link rel="stylesheet" href="./style.css" />
  </head>
</html>
```

```css
/* style.css file */
h1 {
  background: red;
}
```

> [!important]
>
> 1. On the diagrams above, `css_code` references to the CSS definitions used to apply styles on our website, defined by our CSS language.
> 2. `css_file.css` references the file path and name of the files where the CSS code was created.
> 3. As already discussed before, the `href` on the `anchor tag element` is responsible for indicating the location of links on webpages between different HTML files. Here the idea is somewhat similar, since we are creating a link between the two different files, the `css_file.css` and `html_file.html`, by creating a reference between `css_file.css`to `html_file.html`, in which we need to provide the location of `css_file.css`.
> 4. We also see another attribute on the link tag used when we desire to style our HTML using the **external styling** method: the `rel` attribute.
>
>    This attriute describes the relationship between the linked file to the website, and in that case, we are defining that relationship as an stylesheet.
>
> 5. The CSS code is mainly formed by a set of rules that is formed by a selector which contains sets of key-value pairs on the format `key: value`, where the **key** refers to the **property** we want to change and **value** refers to **the value that property will be set to**, eg. `background: blue`, which is telling that any element that has this style applied will have the backgroung color set to blue.

<hr>

## CSS Selectors

**CSS selectors** exist so us developer can define on our code what **HTML element** we want to style.

So **CSS selectors** are important part of CSS styling when we are either using the internal or external CSS styling methods.

When using internal or external CSS styling, as already decribed above, CSS code is formed by "rules" just as as shown in snippet of code below:

```css
selector1 {
  property1_for_selector_1: value1_for_selector_1;
  property2_for_selector_1: value2_for_selector_1;
  ...
  propertyN_for_selector_1: valueN_for_selector_2;
}
selector2 {
  property1_for_selector_2: value1_for_selector_2;
  property2_for_selector_2: value2_for_selector_2;
  ...;
  propertyN_for_selector_2: valueN_for_selector_2;
}
...
selectorN {
  property1_for_selector_N: value1_for_selector_N;
  property2_for_selector_N: value2_for_selector_N;
  ...;
  propertyN_for_selector_N: valueN_for_selector_N;
}
```

### Types of Selectors:

In CSS code, can use various types of selectors in order to define where and how we will style our HTML website:

#### Element Selector (tag):

This is the most basic kind of selector and it targets **all HTML elements** defined by the given tag. The follwing snippet of code displays how this can be used:

```css
tag {
  property: value;
  ...;
}
```

where, `tag` will be replaced by any HTML exising tag, such as `h1`, `p`, `a`, etc.

So as a practical example, let's suppose that we desire to change the text color of all our `h3` elements to green. This could be done like this:

```css
h3 {
  color: green;
}
```

> [!note]
> From the snippet of code above, we expect that all `h3` elements on a given website will have their text color set to `green`.

#### Class Selector (.class-name):

The class selector works in a similar way to the element selector. The difference between the element selector and the class selector, is that the CSS styling will be applied to all the HTML elements that have a class attribute set to the class name used on the CSS rule.

```css
.class-name {
  property: value;
}
```

> [!tip]
> Classes in **CSS** is used when we desire to create "groups" of elements which will share the same CSS styling rules.
>
> To better explain what classes are, let's imagine the following scenario, in which we have 8 students organized into 4 teams, and each team will have a different school uniform color: red, green, blue and yellow.
>
> If we convert this analogy into **HTML** and **CSS** code, we would have something similar to the snippets of code below, where we use our **CSS** to define the uniform color for the groups of students and the `class` attribute on each student (inside our **HTML** file) to tell the students which uniform color they would be using:
>
> ```css
> .r-uniform {
>   uniform: red;
> }
> .b-uniform {
>   uniform: blue;
> }
> .y-uniform {
>   uniform: yellow;
> }
> .g-uniform {
>   uniform: green;
> }
> ```
>
> ```html
> <student class="r-uniform">Student 1 is from red team</student>
> <student class="b-uniform">Student 2 is from blue team</student>
> <student class="y-uniform">Student 3 is from yellow team</student>
> <student class="g-uniform">Student 4 is from green team</student>
> <student class="y-uniform">Student 5 is from yellow team</student>
> <student class="r-uniform">Student 6 is from red team</student>
> <student class="g-uniform">Student 7 is from green team</student>
> <student class="b-uniform">Student 8 is from blue team</student>
> ```

In a more realistic use case - using existent HTML tags and CSS selectors, we can use this selector like shown in the example below:

```css
p {
  background: aquamarine;
}
.red-p {
  color: red;
}
```

```html
<!-- html with link to the css file -->
<p>This is a paragraph</p>
<p class="red-p">This is a red paragraph</p>
```

> [!note]
> From the snippets of code above and what we know so far about CSS, it's expected to:
>
> 1. The `p` selector applies a background color of `aquamarine` to all the paragraphs in the HTML file
> 1. The `.red-p` applies the color red to the text inside the second paragraph, because this is the only paragraph which has the attribute `class='red-p'`

> [!important]
> When working with class selectors, the CSS styling will be applied to any HTML element with the class attribute set to a declared class on our CSS code.
>
> This means that in the code below, both `h1` and `p` will have the same styling because they are grouped within the same class, while the `h2` won't have any style:
>
> ```html
> <h1 class="my-class">Text will be styled</h1>
> <h2>Text won't be styled</h2>
> <p class="my-class">Text will be styled</p>
> ```

#### Id Selector (#id-name):

The id selector works in a similar way to the class selector. This means that when using this kind of selector, the element that we are selecting will require the use of a global attribute `id`, set to `id-name`.

This is used when we want to target a single HTML element, because, if we think about it, personal ids are unique and so, HTML element ids should be also unique, **per HTML file**.

> [!tip]
> To understand better how the id selector works let's assume the following scenario: in a volleyball team, we have 6 players in which of them is the captain of the team. All the players of the team can share the uniform color, while the captain itself will have a different uniform color.
>
> if we try to represent this using HTML and CSS code, this is how it would like:
>
> ```css
> .team {
>   uniform: red;
> }
> #captain {
>   uniform: white;
> }
> ```
>
> ```html
> <player class="team">Player 1</player>
> <player class="team">Player 2</player>
> <player id="captain" class="team">Player 3 - I am the captain</player>
> <player class="team">Player 4</player>
> <player class="team">Player 5</player>
> <player class="team">Player 6</player>
> ```

Using existing HTML elements and CSS selectors, a real use case, we could do something like this:

```css
.team {
  color: red;
}
#captain {
  color: blue;
}
```

```html
<p class="team">Player 1</p>
<p class="team">Player 2</p>
<p id="captain" class="team">Player 3 - I am the captain</p>
<p class="team">Player 4</p>
<p class="team">Player 5</p>
<p class="team">Player 6</p>
```

> [!note]
> From the code above and what we know so far about CSS, it's expected to:
>
> 1. The `.team` selector applies a text color of `red` to all the elements with the `class='team'` attribute
> 1. The `#captain` selector applies a text color of `blue` to the unique paragraph with the `id='captain'` attribute
> 1. The styling defined on `#captain` will overwrite the styling defined on `.team` - this happens because of CSS specificty levels, which it's gonna be detailed in a later moment.

#### Attribute Selector (tag[attribute] or tag[attribute=value]):

This kind of selector is used when we desire to apply specific styles to all HTML elements that share a common attribute.

To better understand this, let's consider the following scenario: in a chess game we have the total of 32 pieces, which can be black or white. We can group those pieces by defining them an attribute, like for example piece-color with the values black and white.

Transcribing this into HTML and CSS code, we can come up with:

```css
piece[piece-color='white'] {
  color: white;
}

piece[piece-color='black'] {
  color: black;
}
```

```html
<piece piece-color="white">King</piece>
<piece piece-color="white">Queen</piece>
<piece piece-color="white">Bishops</piece>
<piece piece-color="white">Knights</piece>
<piece piece-color="white">Towers</piece>
<piece piece-color="white">Pawns</piece>

<piece piece-color="black">King</piece>
<piece piece-color="black">Queen</piece>
<piece piece-color="black">Bishops</piece>
<piece piece-color="black">Knights</piece>
<piece piece-color="black">Towers</piece>
<piece piece-color="black">Pawns</piece>
```

In a real use-case, this can be used like in the following code:

```css
h2 {
  color: blue;
}
h2[draggable] {
  color: red;
}
h2[text-color='green'] {
  color: green;
}
```

```html
<h2 draggable="true">I am draggable, so my color is red</h2>
<h2>I am not draggable, so my color is blue</h2>
<h2 text-color="green">
  I am not draggable, but I have my text color green - and guess why?
</h2>
<h2 draggable="true">I am draggable, so my color is red</h2>
<h2>I am not draggable, so my color is blue</h2>
```

So as expected, in the code above, all `h2` elements which have the common attribute `draggable` will have their text color set to `red`, the all `h2` elements with the attribute `text-color='green'` will have their text color set to `green` and the remaining ones will have the text color set to `blue`.

#### Universal selector (\*):

This selector is used to select everything at once inside an HTML file, independently of element type, class, id or attribute set.

A use-case of this attribute can be found below:

```css
* {
  color: green;
}
```

```html
<h1> I am a heading</p>
<h2 id='red-text'>I am another heading</h2>
<p class='blue-text'>And i'm a paragraph</p>
<ul draggable="true">
  <li>Pleasure to meet you! List item here!</li>
</ul>
```

Because we have  **no other CSS rules** defined, what we expect in this case is simply that everything in the **HTML file** to have have the text color set to `green`.