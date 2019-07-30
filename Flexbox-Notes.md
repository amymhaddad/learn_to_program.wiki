# Flexbox Explained

For each of the directions below, add these declarations to the existing ul or li elements.

The first grouping has to do with the flex-container, or the ul in this example.

### 1. ul { display: flex; }
This gets everything on a single line. By default, the direction is in a row and in standard order.

### 2. ul {display: flex; flex-direction: ***; }
*** can equal row, row-reverse, column, column-reverse
flex-direction orders the individual items.

It takes the elements and places them in a single row or a single column. Ordering is either in source order or the reverse of the source order. Flex-direction defines our main axis.

### 3. ul { display: flex; flex-direction: as before, flex-wrap: ***;}
*** can equal wrap, wrap-reverse, or nowrap

flex-direction orders the individual items.
flex-wrap orders the rows/columns created

Default: flex-direction = row and flex-wrap = no-wrap

### 4. ul { display: flex; flex-flow: ***;}
flex-flow is shorthand for flex-direction and flex-wrap
(remember, the default is: row, no-wrap)

Instead of: `flex-direction: row; flex-wrap: wrap;`

Write: `flex-flow: row nowrap`

It takes two arguments, just like the individual properties.
Example: row wrap, row-reverse wrap, column nowrap, column-reverse wrap-reverse, etc
Just because the row/column is reversed does not mean the wrap has to be reversed

### 5. ul { display: flex; flex-flow: row wrap; justify-content: ***; }
### justify-content - _How items are organized HORIZONTALLY_
justify-content determines how the individual items(ie, boxes) are distributed. Think: the whitespace between boxes.

**Attributes for justify-content:**
* flex-start - (default) Everything is pushed to the left-side
* flex-end - Everything pushed to the END (ie, right-side)
* center - Center the boxes
* space-between - Push boxes to the ends (right and left); take the remaining space and divide it evenly between the boxes. This means: the boxes are pushed to the very ends on each side AND the space between the boxes is the same.
* space-around - Some space on each end and space between each box.
Think: space-around: there's space AROUND the boxes.
* space-evenly - same space between each box AND the same space on each side.

NOTE: justify-content is put on parent but applies to the children. That is, how the children (ie, items) are displayed horizontally.

Justify content determines the distribution of the flex-items within the flex-container on the main axis — in other words, **how should space be allocated relative to the width of each item?**
If flex-direction is row, then horizontal is the main axis. When flex-direction is column, then column is the main axis.

### 6. ul { display: flex; flex-flow: row wrap; justify-content: center;  height: 400px;}
NOTE: `height` attribute expands (or reduces) the height of the box (ie, the li)

This artificially gives our row some height. In the next step, we’ll try some cross axis alignment. Since we’re working with a row, the cross axis is the vertical axis.

### 7. ul { display: flex; flex-flow: row wrap; justify-content: center;  height: 400px; align-items: ***}
### align-items - _how items are organized VERTICALLY_

NOTE: Put align-items on the parent but it applies to the children. That is, how the children (ie, items) are displayed vertically.

**Attributes for align-items:**
* flex-start - Push items to the TOP of the parent container
* flex-end - Push items to the BOTTOM of the parent container
* center - Center items vertically
* baseline
* stretch - default - stretch to fit entire space

This aligns our items on the cross axis. Since we’re working with a row currently, this is aligning elements in vertical space. 

The next set of properties are about the individual flex-items, or the li’s in this example.

## align-content
* Use it to set how multiple lines are spaced apart from each other. 
* Determines spacing BETWEEN lines within the flex container when there's extra space on the cross-axis
vs align-items determines how the items as a whole are aligned within the container

* It has no effect when items are in a single line. 

The align-content property accepts 6 different values:

* **flex-start**: lines packed to the start of the container
* ** flex-end**: lines packed to the end of the container
* **center**: lines packed to the center of the container
* **space-between**: lines evenly distributed; the first line is at the start of the container while the last one is at the end
* **space-around**: lines evenly distributed with equal space between them
* **stretch (default)**: lines stretch to take up the remaining space




### Children Attributes
### 8. .flex2{ border: 2px dotted blue; order: ***; }
*** can be an integer.

Use `order` to change the order of an item(s), so an item appears in EXACTLY the order you want. By default, each item has an order:1. BUT I've set different classes for each <li> in my html. By calling a specific class and setting the order to a different number, I change the order.

Ex in html:
`<li class="flex2">2 Illum facere saepe nam praesentium.</li>`

Ex in css:
.flex2 { 
	border: 2px dashed blue; 
	**order: 2**
}

This takes the item in html assigned to the flex2 class and moves it to the end of the list.


* 2 will move the .flex2 boxes to the end of the list
* -1 will move them to the start of the list. 
* 0 is neutral. 

The border styling is to help us differentiate between the li’s with the .flex2 class and those that don’t have it.

### 9. .flex2{ border: 2px dotted blue; flex-basis: ***; }

* Do NOT use `width: ` with flexbox! Use `flex-basis` instead.
* flex-basis determines the approximate width of the items. Use % `flex-basis: 25%`
THINK: flex-basis forms the base or WIDTH

* flex-grow and flex-shrink determine how fast an item grows or shrinks
`flex: 2 1 25%` says grow this item 2x as fast and to 25%

* `flex `is shorthand for: flex-growth | flex-shrink | flex-basis 

*`flex: 2 1 25%` think: grow | shrink | flex-basis

* flex default is flex: 0 1 auto

**flex-basis vs width**
flex-basis is analogous to width, but not quite the same thing. Width is an _absolute measurement_ — an element is that wide, all the time. We can measure width in relative units (say 25% instead of 250px), but in the end, the measurement itself never changes. For flex-basis, we try to achieve a given width with the space available. It could be smaller than this width, or it could be wider, depending on the extra space and how that’s supposed to be distributed. Distribution of extra space is controlled by flex-grow and flex-shrink (below).

### 10. .flex2{ border: 2px dotted blue; flex-grow: ***; }
*** can be 0 or a positive integer. (It won’t break with a negative integer, but it won’t do anything either.)
Flex-grow, like flex-shrink (below), distributes extra space once each element is displayed on the page. In this example, our flex-items are center-aligned (see justify-content: center on the ul). By assigning a value to flex-grow, any extra space will be assigned in greater proportion to this element, making it larger relative to the other items. Note there is no unit with this measurement — it’s simply a proportion.

### 11. .flex2{ border: 2px dotted blue; flex-shrink: ***; }
*** can be 0 or a positive integer. (It won’t break with a negative integer, but it won’t do anything either.)
Flex-shrink controls what happens to extra space as elements shrink.  By assigning a value to flex-shrink, as elements get smaller on the page, this element will get smaller faster than the others. Note there is no unit with this measurement — it’s simply a proportion.

### 12. .flex2{ border: 2px dotted blue; flex: G S B; }
G = flex-grow
S = flex-shrink
B = flex-basis

## 13. align-self
Apply align-self to invidual items (ie, children). 

* It accepts the same values as align-items. 
* It makes possible to override the align-items value for specific flex items.

`pond {display: flex; **align-items: flex-start;**}`

`.yellow {**align-self: flex-end;}**`


# Flexbox notes:
When the flex direction is a column, **justify-content** changes to the **vertical** and align-items to the horizontal.

ex:
pond {display: flex; flex-direction: column; justify-content: flex-end;}


