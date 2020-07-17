By [[zx@jen-kramer]] on [[frontend-masters]]
**src:**
- [Slides and files](https://github.com/jen4web/fem-layout/)
- [Videos](https://frontendmasters.com/courses/css-grids-flexbox/)
- [My files](~/Projects/personal/JordanLearnsToCode/Frontend\ Masters/Jen\ Kramer/CSS\ Grids\ and\ Flexbox\ for\ Responsive\ Design/)


## Introduction and Setup
***Notes from [[2020-06-15]] below***
- Restarted the course to complete the exercises rather than just watch

---
## Floats
- Floats and tables are the old way of laying out html. These should almost never be used to layout a modern webpage.

---
## Flexbox
- Flexbox is widely supported across most browsers. Even IE10 has partial support.

---
## Flexbox Grid
- You can create a type of "grid" layout using flexbox, but it has it's limitations, mainly, you can only layout in a layered way. Either in rows or columns nested within eachother.

---
## Flexbox Exercises
- Was able to complete each exercise, the "complexity" for me comes in when figuring out what flex basis and flex grow/shrink properties to use at each viewport width.

---
## Responsive Images
***Notes from [[2020-06-12]] and [[2020-06-15]] below***
### Image Downloads and Performance
- [x] Read article on [Media Query & Asset Downloading Results](https://timkadlec.com/2012/04/media-query-asset-downloading-results/)
	- #TIL It's important to set min and max media queries if we wish to only load a background image on desktop or on mobile. A majority of browsers will not fetch the image if the screen size is too big/small, thus improving performance of app.
### Code Demo: Background Images
- [Responsive image polyfill for older browers](http://scottjehl.github.io/picturefill/)

---
## [[css-grid]]
***Notes from [[2020-06-15]] below***
- Same parent child relationship that [[css-flexbox]] has.
- Even though some mobile browsers may not support Grid (Opera) you typically are not aligning content side by side, just one on top of another.
- Polyfill:
	- Old spec: https://github.com/codler/Grid-Layout-Polyfill
	- New spec: https://github.com/FremyCompany/css-grid-polyfill/
- Fallbacks:
	- @supports may help with all but IE browsers: https://developer.mozilla.org/en-US/docs/Web/CSS/@supports
		- Best practice to put the forward-most thinking code within `@supports` blocks because most of the modern browsers you should care about also support `@supports`. 
	-  Rachel Andrew: Grid "fallbacks" and overrides https://rachelandrew.co.uk/css/cheatsheets/grid-fallbacks
- Named grid template areas (header, footer, etc):
http://gridbyexample.com/examples/#example11
- You can also call out patterns (some number of rows and/or columns)
- We will cover this later in the day after we master this first type of syntax
- **Implicit grid** by not explicitly implying where extra columns go, Grid will guess based on the columns and rows you've specified.

***Notes from [[2020-06-16]] below***


```CSS
.class-selector {
		grid-template-columns: repeat(4, 4fr); /* element width divided into 4 fractions, and then size each of those fractions into 4 fractions (16 fractions total). */
		grid-template-rows: repeat(5, auto); /* element height divided into 5 rows, and then size each of those fractions automatically based on the content. */
	}
```
> - Using `grid-template` values does most of the magic for sizing, and then assigning specific values for `grid-column` or `grid-row` places an element in a specific space.
- Bad to mix units with pixels, percentages, ems. etc.
- [CSS Flexbox cheatsheet](https://static.frontendmasters.com/resources/2017-10-03-responsive-web-design-flexbox-css-grid/Flexbox-and-CSS-Grid-Properties-Cheat-Sheet.pdf)
### Grid Area
- When defining `grid-template-areas`, `.` or `...` dot becomes empty space.

### Nesting CSS Grids
- Typically Flexbox is best within Grid, but you can add more grid elements within an existing grid. Always direct parent child relationship.
- https://gridbyexample.com/

---
## Wrapping Up
- Website layout: Grid > Flexbox > Floats
- Content layout: Grid < Flexbox > Floats
- Grid + Flexbox = <3
- Grid is always two dimensional, spanning both columns and rows. You can "accidentally" hide content by putting bunches of elements in the same space.
- Flexbox is one dimensional, spanning either columns or rows.
- Both Grid and Flexbox can be nested within eachother.
- Flexbox is more cross browser compatable.