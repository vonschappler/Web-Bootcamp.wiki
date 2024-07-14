p## What is HTML

HTML stands for HyperText Markup Language. We can break this definition in order to have a better understand of what this means:

- **HyperText**: makes reference to pieces of text that links one document to another (an HTML file to another). This pieces of text are also called **HyperLinks**
- **Markup Language**: makes reference to **markings** on the document, created by declaring **HTML tags** on the HTML file code, which require a opening tag `<>` and a closing `</>` with some content in between those tags, in order to be propertly declared - note that different **marking types** require different names inside the opening and closing tags

<hr>

## The Heading (h) tag

As already discussed, HTML tags declarations always start with an opening tag `<>` and finish with a closing tag `</>`. When dealing with headings those tags are declared by `<h>` and `</h>`, **which allows us to make use of 6 variations (levels)**, as shown in the code below:

```html
<h1>This variation h1</h1>
<h2>This variation h2</h2>
<h3>This variation h3</h3>
<h4>This variation h4</h4>
<h5>This variation h5</h5>
<h6>This variation h6</h6>
```

> [!note]
> A HTML element is composed by 3 pieces: **opening tag**, **content** and **closing tag**
>
> ```mermaid
>  flowchart LR
>    subgraph "HTML Element"
>      direction LR
>      a["#lt;tagname>"]---b[content]--- c["#lt;tagname/>"]
>    end
> ```

When it comes to headings there are some convetions:

| Don't                     | Do                                  |
| ------------------------- | ----------------------------------- |
| Add multiple `<h1>`       | Create the correct hyerarchy levels |
| Don't skip heading levels | Follow the hyerachy levels          |

<hr>

## The Paragraph (p) tag

The paragraph element is used in a similar way to the `<h>` element. The difference between both elements is that the paragraph don't have variations.

```html
<p>This is a paragraph</p>
```

Without the paragraph, the plain text written inside the **HTML** file would be placed in a single line, making it impossible to define where a paragraph ends and the other starts. Another application of this tag is to help users with screen reader to understand and have a better control (like for example skipping paragraphs) of the contents into the HTML file.

```mermaid
flowchart TD
  subgraph "Without paragraph"
    direction LR
    a["Paragragh one. Paragraph two."]
  end
  subgraph "With paragraph"
    direction LR
    b["Paragragh one.
      Paragraph two."]
    c["#lt;p>Paragraph one.#lt;/p>
      #lt;p>Paragraph two.#lt;/p>"]
  end
c -- renders on screen --> b
```

<hr>

## Self-closing tags and the void elements `<hr />` and `<br />`

So far, we have working with non-void elements. Those elements anre named like so because they need some sort of content between the **opening** and **closing tags**.

Now it's time for us to understand a bit of different types of HTML elements - the **void elements**. Those elements are elements represented by a different HTML markdown, because they don't have a closing tag.

They are defined a bit differently from what we have seen so far and also we need to keep in mind that we are **not allowed** to place any content on those kind of elements.

```mermaid
flowchart LR
  subgraph "HTML Element"
    direction LR
    a["#lt;tagname />"]
  end
```

Below we provide a list of some HTML voide elements:

```html
<hr />
<!-- this is the horizontal rule element-->
<br />
<!-- this is the break row element-->
```

When it comes to break row elements:

1. Don't use the `<br />` element to create multiple paragraphs
1. Do create multiple paragraphs to when required
