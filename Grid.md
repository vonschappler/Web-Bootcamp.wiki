## Using grid (`display: grid`)

Grid is a nother display mode which can be used to create responsive layouts. Grids are largely used when the desired layout is **too complex** to be created just using **flex**.

> [!tip]
>
> Modern websites are created with a complex composition for both **grid** and **flex**. The decision on wether to use it or not, where to use, how to use, comes from the developer when trying to create the right code to reproduce a specific design.

> [!note]
>
> 1.  **Flex** helps to align content in a **one dimentional container**
> 2.  **Grid** Helps to align content in a **two dimentional container**, replicating a **table-like** structure, formed by columns and rows

The snippets of code below show how to use grid layouts:

```css
.selector {
  display: grid;
  grid-template-rows: 1fr 2fr;
  grid-template-columns: 1fr 1fr;
  gap: 5px;
}
```

```html
<div class="selector">
  <p>Grid item 1</p>
  <p>Grid item 2</p>
  <p>Grid item 3</p>
  <p>Grid item 4</p>
</div>
```

As mentioned above, `display: grid` is used to replicate table-like designs. This means that when making use of this property to create a **grid** container, it's required that we also define a template for the grid using the properties `grid-template-cols` for defining how many columns our "grid table will contain per row and `grid-template-rows` to specify how many rows the grid table will have.

More about these properties will be provided later in this document.

<hr>

## Grid sizing

Previously when we started talking about grid, we made use of two grid properties in order to create our "grid table". Those properties were `grid-template-rows` and `grid-template-columns`.

It's now time to understand how those two properties work and what is their actual role when it comes to **grid sizing**.

Both properties take as parameters the size we want to provide to the children elements of the grid. If we want to specify more item sizes, those should come separated by spaces.

```css
.selector1 {
  display: grid;
  grid-template-columns: width1 width2 width3;
  grid-template-rows: height1 height2 height3;
}

.selector2 {
  display: grid;
  grid-template: width1 width2 / heigh1 height2;
}
```

Basically, the snippet of code above is indicating that our "grid table" will be created as a 3x3 table, where the columns width are defined by `width1`, `width2` and `width3`, on the same way that a similar concept applies to the rows.

Note that `.selector2` is an alternative way of defining grid templates, in where the values **BEFORE** the `/` are used for the **rows** definition while the ones after it are used to define the **columns** for the given grid template, making that a short-hand way to define **grid templates**.

Though, we can define these columns and sizes in various ways:

1. **Using fixed dimensions** - the parameters are provided with non relative units.

   > [!important]
   >
   > 1. Using fixed dimensions on your templates, creates a **non-responsive** grid!
   > 2. Even though em/rem are relative units, they are still taken as **fixed units** when it comes to grid layouts. This happens because these units are relative to the parent / root of the page (respectively) and not relative to the container itself

2. Using the special keyword **auto** - using the keyword auto will provide some responsiviness to the grid template we are working at, for the specific row/columns where the dimension was set to auto

   > [!important]
   >
   > Setting **auto** as the size of a row will make it in a way that the height of the row will **fit to the content** inside it, while setting **auto** to the size of a column will make the column to take as much space as possible to make the container fit it's parent width!

3. **Using fractional dimensions (`fr`)** - normaly it's the way in which grid templates are defined.

   This also provide some responsiveness to the template while defining a fractional ratio size between the dimensions provided and the grid items will grow and shrink in a way that he defined fractional ratio remains the same between their sizes.

4. **Using min-max (`minmax(minValue, maxValue)`)** - this specifies the minimum AND the maximum sizes the children elements of the grid can assume.

   This means that the grid items **will grow UP TO the maximum** size defined and **shrink until the minimum size** defined, when the viewport size changes. Note that this definition is commonly used when setting columns template and always given **fixed** units.

5. **Using repeat (`repeat(count, dimension)`)** - this is used when we wish to provide a certain number of rows or columns with the same dimmension (width for columns or height for rows)

> [!important]
>
> While working with grids, there are a few things to consider:
>
> 1. If we defined a grid with less columns than grid-items to be placed within it, the remaning items that do not fit the columns template will automatically wrap to the next grid-row
> 1. If we have have more items that then total of cells defined on the template (columnCount x rowCount), the remaning elements will wrap to a new row with it's own height set to auto, while keeping the columns width defined on the grid template.
> 1. We can use the properties `grid-auto-rows` and/or `grid-auto-columns` if we wish to bypass the conditions above. Setting those properties will cause the grid to expand in row/column count while creating the new children with the size defined as the value given to this property

<hr>

## Grid placement

When talking about grids, there are some key concepts we need to review, before we enter on the grid placement subject. Those concepts are:

1. **Grid container**: the space defined by a table like structure
1. **Grid items**: each item defined on the **grid container**
1. **Grid tracks**: those can be either the rowslike structure (**row tracks**) or the columns (**column tracks**) that structure the **grid container**, sidzed by the properties `grid-template-rows` and `grid-template-areas`, respectively
1. **Grid cell**: the smallest unit limited by the **grid tracks**, used to create **grid items**, which can be created as being a single cell or multiple cells
1. **Grid lines**: the lines that limit each **grid cell** controled by the property `gap` - used to set the height or width of those lines - which do noy fit any content
1. **Grid items** are placed on the first empty grid item by default - unless specified otherwise using the property `order`

Knowing these key concepts is important to create custom **grid layouts**, in where we can have different grid items sizing and placement.

### "Expanding" grid items (`grid-column` and `grid-row`):

If we keep in mind that **grid containers** are table like structures, we can size our columns and rows, by making use of the CSS properties `grid-column` and `grid-row` to span (extend) them alongside columns or rows respectivelly.

The snippet of code below shows how to use this property:

```css
/* creates a 3x3 grid template */
.container-selector {
  display: grid;
  grid-template-rows: repeat(3, 1fr);
  grid-template-columns: repeat(3, 1fr);
}

/*
  expands an item 2 rows:
  goes from row track 1 to row track 3
 */
.expand-row {
  grid-row: span 2;
}

/*
  expands an item 3 columns:
  goes from column track 1 to colum track 4
*/
.expand-col {
  grid-column: span 3;
}
```

> [!tip]
> Note that using this property is a short hand for two other properties related to itm `grid-*-start` and `grid-*-end` (where \* is either **row** or **column**).
>
> 1. **`grid-row-start`** and **`grid-column-start`** are used to define the starting track of a grid item
> 2. **`grid-row-end`** and **`grid-column-end`** are used to define the end track of a grid item
> 3. Both properties accept a number as value, where the number specifies the track number
>
> ```css
> .expand-col {
>   grid-column-start: start_value;
>   grid-column-end: end_value;
> }
> ```
>
> 4. It's possible to specifi the full set of coordinates for a grid item using the property `grid-area`, like below:
>
> ```css
> .expand-item {
>   grid-area: start_row / start_column / end_row / end_column;
> }
> ```
>
> 5. In order to use `grid-area` as coordinates placement on our code, keep in mind that **ALL grid items** need to be placed using grid area

> [!important]
> One important thing to mention about **grids**, when compared to **flexboxes** is that grid allows overlapping items, meaning that it's possible to make two different items occupy the same **grid cell** when working with the positioning properties for creating even more complex layouts
