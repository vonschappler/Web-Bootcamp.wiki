## The list element (ul/ol) tag

List Elements are largely used in websites to create lists. There are two types of lists:

- **Unordered lists**: the items inside the list are normaly marked with a '&bull; (bullet)' and defined by the opening and closing tags `<ul>` and `</ul>`
- **Ordered lists**: the items inside are normaly marked with cardinal numbers, describing for example an order of activities and defined by the opening and closing tags `<ol>` and `</ol>`

Unlike other HTML elements, the content between the opening and closing tags of list elements are list items, defined by the (respectivelly) opening and closing tags `<li>` and `</li>`.

```html
<ul>
  <li>Item A</li>
  <li>Item B</li>
  <li>Item C</li>
</ul>
<!-- this is an ordered list -->

<ol>
  <li>Step 1</li>
  <li>Step 2</li>
  <li>Step 3</li>
</ol>
<!-- this is an ordered list-->
```

### Nesting and Indentation

As we have seen before, some HTML elements can be placed inside others, like in the **unordered** and **ordered** lists. When HTML elements / tags are placed within another, we call this **nesting**.

Most programming text editors will organize this estrucutre in what we call indented code - because the internal items will be shift from the original alignment creating "invisible marks" called indentation.

In some cases, like for example when working with lists, it's totally possible and sometimes necessary to add lists inside lists and always use the correct indentantion so we can easly understand the structure of the code written.

```html
<ul>
  <li>Item A</li>
  <ol>
    <li>Step 1</li>
    <li>Step 2</li>
    <li>Step 3</li>
  </ol>
  <li>
    Item B
    <ul>
      <li>SubItem A</li>
      <li>SubItem B</li>
      <li>SubItem C</li>
    </ul>
  </li>
  <li>Item C</li>
</ul>
```

<hr>

## HTML Elements attributes

When we desire to provide additional information to HTML elements we can achive this by using **attributes**. Those attributes are always specified on the opening tag of the element. Elements can have one or more attributes, as long as they separated by spaces and placed inside the opening tag.

Those attributes can either be specific or or global. The **specific** attributes are attributes that can be with in a given HTML tag, while **global** attributes are attributes shared with all the HTML tags.

```mermaid
flowchart LR
  subgraph "HTML Element with attributes"
    direction LR
    a["#lt;tagname attribute1=value1 attribute2=value2 ...>"]---b[content]--- c["#lt;tagname/>"]
  end
  subgraph "Void HTML Element with attributes"
    direction LR
    d["#lt;tagname attribute1=value1 attribute2=value2 ... />"]
  end
```

> [!note]
> On the diagram above, `...` means that we can add as many attribues as we need / require within the tag

### The Anchor (a) tag

One of the most used tags that required attributes is the anchor tag `<a>`, which is used to create hyperlinks on websites. This tag, in order to be converted into an "active" hyperlink and provide the interactivity that allows switching between pages, makes use of the attribute `href` - which provides the **target** of the hyperlink, followed by the page we want to redirect when the used clicks the hyperlink.

```html
<a href="https://www.google.com">A link to google</a>
<a href="https://www.outlook.com">A link to outlook</a>
```

<hr>

### The Image (img) tag

Images are a pretty important part of any website. Websites with images have better visibility and this is why use the voidl element `<img />` for adding images to sites.

Image tags usually require two attributes:

- **src** which is the path/location to the image file we want to show on the website
- **alt** which is a short description for the image - this text will be used on screen readers and in case the website can't display the image set on the `src` atribute, it'll displays this text instead.

```html
<img src="path/to/image_file.ext" alt="description of the image" />
```
