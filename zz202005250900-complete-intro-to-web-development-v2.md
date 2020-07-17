#project #webdev #online-course

src: https://btholt.github.io/intro-to-web-dev-v2/
By [[@Brian Holt]] via [[frontend-masters]]
Started: 2020-05-25

[Videos on Frontend Masters](https://frontendmasters.com/courses/web-development-v2/)

---
## Intro
***Notes from [[2020-05-25]] below***

- What is the line between "stealing" code and creating something new by forking?
	- Read Licensing, if MIT license, as long as you acknowledge source of code it's okay to fork and write over.
- [[html]] and  [[css]] are [[Declarative Language]]s.
	- HMTL: Raw building materials
	- CSS: Blueprints, Stylistic Presentation
	- A site without interactions is complete here.
	- JavaScript is full fledged programming language that "runs" code.
	-  Deprecated - Used to be in use, not in use any longer (or going out of use). aka Outdated. Refers to functions or elements that are in the process of being replaced by newer ones.

---

## Learning HTML
### Basic HTML Tags:
- Headings: `h1` - h1-h6 
- Paragraph: `p`- Any text you would put into a paragraph. 
- Anchor: `a`- a link to somewhere else
- Divison: `div` - Sort of like a cardboard box, generic container, no semantic meaning. 
- Span: `span` - A container for small pieces of text
- Lists:  `ul` / `ol` Un/Ordered Lists > `li` List item.
- Buttons:	`button` - Does not do anything out of the box, a hook for JavaScript. Best option for accessibility, instead of using a div. Screenreaders look for buttons, not divs.
- Images: `img` - This is a self closing tag. Every image needs a source `src` and should contain an `alt` to define what the image is showing (for accesibility reasons). You can put images on a page via CSS, but *only if purely decorative (i.e. background image)*.
- Inputs: `input` - Browser inputs e.g. for forms.
	- Text Area: `textarea` - A larger input to accomodate larger bodies of text. You can leave them empty or with text prefilled.
	- Select: `select` > `option` - A selection list with defined options. (See [this cool jquery library written by Harvest team](https://harvesthq.github.io/chosen))
- Forms: `form` - A group containing a bunch of inputs.
- Tables: `table` > `tr` row (vertical split) > `td` data (horizontal split) - If you have tabular data, use tables, DO NOT USE FOR LAYOUTS! LOL
- Text Emphasis: Bold: `strong`, Italics: `em`
- Other important tags: `head`, `header`, `footer`, `nav`, `article`, `section`. The more specific the tag, the more machine readable your website becomes.

### Addtional Notes:
- Constantly will need to fix cross browser problems with the way things render. E.g Chrome / Firefox / Safari / Mobile Safari / Edge etc

### HTML Comments
- Ideally, code is so specific and easy to read that comments are not necessary.
- HTML comments are specified by `<!-- Comment Here -->`
- Goal: ==Optimize your code for maintainability.== Things will break, spend time making it *right*, but don't go overboard with comments.
	- Developers will frequently change code, but not update/delete comments. Thus leaving future-self / future-devs with outdated comments making the code confusing.


### HTML Attributes
***Notes from [[2020-05-26]] below***
- Tags vs elements: tags are differentiated by types and instances. An element is one instance of a tag.
- Attributes are additional information passed to the browser along with the tags, they impact the UI/UX, for example they trigger JS, they validate inputs, they give screen readers descriptive text, etc.

### HTML Classes
- Special attributes that can go on any tag. Allows more specific tagging by class with your CSS.
- Not used by anyone but you, the developer. Give good names.

### HTML IDs
- Must be specific to only one element on a webpage.
- Not reusable, *aim is to limit to one within website*.
- Think of it as a sledgehammer, use classes for reusable items.
- Some people feel it is bad code if you use ids repeatedly within website.
- Most useful for deep linking within specific section of webpage.

### Naming and Semantics
- Generally, with classes, name things as close to what they *do*, and not what they look like.
- Optimize for future self and future co-developers.
- ==CSS uses “Kabob-case” (dash connecting lines) because it is NOT case sensitive==, thus why in HTML it’s important to use this case with attributes and classes.

### Meta HTML
- “Boilerplate”
- `script`, `style` and `link`tags (first) for linking JavaScript, and (last two) for CSS documents

---
## Learning CSS
### CSS Basics
- CSS = Cascading Stylesheets.
- Set rules of colors, hiding/showing, font, etc.
- As powerful as your artisitry.
- Recommeded taking courses by [[zx@sarah-drasner]] and [[zx@shirly-wu]] to learn CSS.

### CSS Rules
***Notes from [[2020-05-27]] below***
- Each rule contains *at least* one selector, one property, and one value.
	- There are over 300 properties in CSS https://meiert.com/en/indices/css-properties/.	
- Colors CSS understands: hexidecimal, rgb, hsl, and 150 different named colors.
- Measurements: Mostly will only use `px` (absolute, not literally the size of a pixel), `em` (relative to font sizing of a lowercase 'm') or `rem` ('m' measured at the root level) measurements. #TIL 
- `text-transform: uppercase;` can have negative effects when dealing with localization, in certain languages, capitalization changes the meaning.

### Parents and Children
```html
<div>
	<h1>Title</h1>
	<p>Paragraph</p>
</div>
```
> In this example the `div` is the parent of the `h1` element (the "child"), anything another layer up would be considered the "ancestor" of `h1`. The `p` element is the "sibling" of the `h1` element.

- Ancestor and Parent selectors can have an impact even with large degrees of separation.

### CSS Selectors and the Cascade
- **Specificity**: The most specific rule wins (i.e. the selector that is directly on the child element will win vs selector on the parent element)
	- See http://www.standardista.com/css3/css-specificity/ 
- The furthest rule down in the stylesheet wins (i.e. if the selectors are exactly the same)
- Combining classes is done via bunching selectors together without spaces, e.g. `.class1.class2`; adding a space will break the selector, the rule will not be applied as desired.
- ==Spaces are used for descendants==. No matter how many levels deep the descendants are.
- The `>` arrow descendant marker will only select the immediate descendant that matches the selectors provided. This style is called a "Structural Selector". These are usually a bad idea because if the structure changes at all, then the CSS rules could break.
- ==Classes are more specific than tags==, so one tag and one class would lose to two classes and no tag.
	- Ideally, CSS selectors should not be styled by both tags and classes, rather, by one or the other.

### IDs and !important
***Notes from [[2020-05-30]] below***
- Don't use these if at all possible. Ask "How did I get here" if you end up using these.
- These are "wrecking balls". Only use when absolutely necessary.
- One id will overpower all classes.
- `/*comments in CSS */` - For each new line begin with asterisk (*).
- !important will overpower ids.
- In most cases, its lazy development if relying on ids and !important rules.

### Pseudoclasses
- e.g. `:hover`  `:focus` `:active` `:first-child` `:last-child` `:nth-child(...)` - Treated like a class in specificity. nth-child selector can also receive formulas.
- See also "Pseudoelements"

### Wildcard selector
- `* {box-sizing: border-box};` specificity of 0, so easy to override, but dangerous.

### Box Model
- `float` is rarely used thanks to modern CSS, used in specific cases.
- It's important to understand "The Box Model" 
- Every tag has a display property associated with it by default. Learning to use the proper HTML tags is usually the best practice.
	- `inline`, `block`, `inline-block`, `flex` and `inline-flex`, `grid` and `inline-grid`, `table`
		- Be wary of using new and flashy things that may not be broadly supported across browsers.
- `height`, `width`, `padding` (inside the border), `border`, `margin` (outside the border) *remember this order.*
- default box-sizing is `content-box` and it does not include padding or border, which makes measurements difficult, more math is required.
	- `border-box` includes not only the content but also the padding and border
		- See article [* { Box-sizing: Border-box } FTW](https://www.paulirish.com/2012/box-sizing-border-box-ftw/)
		- Opponents of using the wildcard selector for border-box sizing as a default is because of performance concerns (which Brian does not feel are real).

### Floats and Flexbox
- The old, bullet-proof of laying things is using the `float` property. (This is required for supporting browsers like IE6)
- ==Floats will never push up higher than a box that comes before it==.
- Flex will automagically adapt spacing and sizing as needed, but the important thing to note is that you need to apply flex to a container to impact it's children, you cannot directly apply flex to an element like you can with float.
	- `flex-direction`, `justify-content`, and `align-items` are key properties used for Flex.
	- See https://css-tricks.com/snippets/css/a-guide-to-flexbox/


### CSS Basics Overview
***Notes from [[2020-05-31]] below***
- Writing default styles then expanding on them with additional class rules will allow for more fine-tuned cascading rules.
- Generally style for specific widths of device screens.

### CSS & Browser Dev Tools
- Can manipulate and create styles directly from the browser.
- Those styles will erase on reload.
- You can edit style sheets from the style editor tabs and save the file to your computer.
- Strengths of Chrome v Firefox dev tools. 
- Firefox dev tools are built in React. And the CSS grid inspector is very powerful.
- Chrome has better performance profiling of JavaScript. 
- Can choose to view websites on specific devices and at specific network speed.


---
## Learning JavaScript
***Notes from [[2020-06-02]] below***
- #TIL #dev-toolkit [Free monospaced font with programming ligatures](https://github.com/tonsky/FiraCode) from [[Mozilla]].

### Programming Fundamentals
- Code is for humans, if for computers, everyone would have to use Assembly.
- Do everything you can to make your code readable, more maintainable, easier to reason on. Make it possible to come back in 5 years and pick up where you left off
- Code is parsed into pieces that computer can understand.
- [[javascript]] is a [[single-threaded]] language, only one thing can be happening at once. It can do things out of order, but not concurrently.
- JavaScript devs prefer using camelCase to make variables and function names more easily readable.
- Can't use keywords to name variables or functions, you will get a SyntaxError from JavaScript's logs.
- You can play around with the JavaScript from the console inside the browser dev tools, you can use it as a [[repl]].

### Loops
- `**` is shorthand for exponential multiplication, `console.log(5*3)` will print out the sum of `5*5*5`
- You can use the `++` (+1) or `--` (-1) on the front of a variable that holds a number, similar to the common practice of putting them on the end of a variable. There is a slight difference in the order

### Functions
***Notes from [[2020-06-05]] below***
- Best Practice - Verbs for functions, Nouns for variables.

### Scope
- Functions have their own levels of scope, look for where the variable is declared or returned to.
- Aim to keep the global scope "unpolluted", if every function can see a variable, it may also change that variable.

### Builtins (e.g. pre-defined methods)
- e.g. 
	- `string.toLowerCase()`
	- `Math.round(N)`
- Look at MDN for references.

### Objects (and Arrays)
- An object contains keys and values. All keys must be unique.

### Context
- `this` generally, `this` refers to the direct object which it is attached to.
- e.g. 
```JavaScript
const me = {
	name: {
		firstName: "Jordan",
		lastName: "Hailey"
	},
	location: {
		city: "Portland",
		state: "Oregon",
		printLocation() {
			return `${this.city}, ${this.state}`;
		}
	},
	whoAmI() {
		return `Hi, I'm ${this.name.firstName}, I currently live in ${this.location.city}, ${this.location.state}.`;
	}
}

console.log(me.whoAmI());
console.log(me.location.printLocation());

```

### Document Object Model (DOM)
- "The bridge" - how JS interacts with HTML and CSS.
	- You write code, then put it out on a server that people can visit. The server sends visitors a copy / render of the html including it's linked CSS and injected JS scripts. The browser reads the page, and executes the JS.
		- When writing and viewing code from your own computer, your computer fakes this process and acts as both the server and client. The harddrive becomes the server.
- Anything you use kabob-case for in CSS you change to camelCase with JS.

### Events and Listeners
- An for an "event" to happen, a selector and an event type must be identified for the JS to be watching for that event, otherwise nothing will be impacted. 
- "focus" event is when an element is selected
- "blur" event is when focus leaves an element

### Event Delegation
- "[[Event Bubbling]]" - When an event fires on an element, after that it "bubbles" up to it's parent and other ancestors, until it reaches the root element.
- If an event parameter is passed into the `addEventListener` function i.e.`....addEventListener('click', function(event){...}` , an event listener's first parameter is always an event object - `event.target` is the tag that the event originated from.
- To stop an event from bubbling up `event.stopPropagation();`
- An example of how to prevent a form submission you would use `event.preventDefault();`

### Reviewing Calculator solution
***Notes from [[2020-06-10]] below***
- #webdev #TIL Should use more a11y colors: https://webaim.org/resources/contrastchecker/ 
	- [x] Add to [[web-development-resources-list]] resources list
- Should have used buttons instead of divs (corrected)
- Load js at end of body. (corrected)
- #TIL #dev-toolkit [Prettier Code formatter for VS Code](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
- `event.target.value` reads from inputs, in this solution I'm using `event.target.textContent`
- [x] Read up on [[Switch Statements]] (`case '...' :` ...do this... `break`) 

---
## Using Ajax and Node.js
### [[AJAX]]
- It stands for "asynchronous [[javascript]] and [[XML]]" which is not what it does. However it morphed and evolved and now it's the term that we use to represent what you do when a website requests more information from a server after the page has loaded.
- [[API]] "Application Programming Interface"
	- e.g. See this list of [Public APIs](https://github.com/toddmotto/public-apis)
- #TIL All caps casing usually is meant to be used for signifying a variable that will never change, ie. a hard coded URL.
- ==`fetch()` is the new and improved way of doing AJAX==
	- What `fetch()` returns is called a **promise** (similar to a callback). A **promise**, like callbacks, allows you to deal with things that don't happen immediately (things that are asynchronous). It is an object that represents the future answer to whatever you asked; when that information comes back, you use the pre-packaged **then** method on it and give it a function to run once that asynchronous action (the API request) finishes.
	- ==It's often useful to do **promise chaining**, where you chain async functions one by one, and thus not causing hang-ups when the data returns and you need to do extra processing over the response object.==
	- It's important to know what kind of data the API will return
- ==#TIL you can create elements in the DOM e.g `document.createElement("img");` (give the element attributes) and then `someParentElement.appendChild(img);`==
- jquery isn't as necessary anymore to interact with the DOM as JavaScript has vastly improved.

### Integrating with Other People's Libraries (think [[javascript]] Cheatcodes)
- Packaged libraries that enable you to experiment with / borrow for more rapid improvements to your own projects.
- For example, see [unpkg](https://unpkg.com/#/)
- [x] Research "[[Destructuring]]"

### Building your Code with [[Node.js]]
- [[Node.js]] is [[javascript]] on the server. 
- #TIL I should learn more about the web application bundler [Parcel](https://parceljs.org/) (written in [[nodejs]] runtime). Adding this to my #webdev #dev-toolkit would be very worthwhile.
- ES6 modules (i.e. `import` and `export`) are not inherently understood by [[Node.js]] and so it has to go through a translation layer before it hits Node.

---
## Learning Git
### [[git]] and [[Bash]]
- #TIL A good reference for understanding [[shell]] in the [[CLI]] https://explainshell.com/
	- Using `man ls` will also show documentation of various commands
- #TIL [[git]] is written by the same person who created [[linux]], [[zx@linus-torvalds]]. 
	- It is the most common Source/Version Control (see [[source-control-management]]) software used today.
	- Really easy to screw up [[git]], for that there are useful resources online like ohshitgit.com

### Using GitHub
***Notes from [[2020-06-11]] below***
- Signal "good" repositories by pinning them on your profile page.
- GitHub is the "Modern Programmers Resume"


***Notes from [[2020-06-12]] below***
- There is nothing preventing someone from "stealing your code" but there are ways to protect yourself and hold the rights to sue someone if they break your #TIL See https://choosealicense.com/ for [[Open Source Licensing]]

---
## Using Node.js
- One server "serves" many clients (i.e. One pizza place serves many hungry patrons)
- `localhost:3000` is an alias for your own computer. The port to connect on is following the colon. 
- Every time a browser connects to a site, it pulls the [[favicon]] every single time.

### Server Routing with Express
- [[expressjs]] is the most popular server framework for [[Node.js]]
```JavaScript
const express = require("express");

const app = express();

app.get("/", function(req, res) {
  res.end("Welcome to my site!");
});

app.get("/compliment", function(req, res) {
  res.end("You look nice today");
});

app.listen(3000);
console.log("listening on http://localhost:3000");

```
- Anytime the client navigates to the server (which is accessed via the server's port 3000), this code will print a welcome message, or a compliment if they navigate to /compliment endpoint.
- **==Never put anything you are not comfortable with the world seeing in the ./public folder of your site.==**
- You can watch router requests via the network tab on the [[browser-developer-tools]]
- See the instructions on [deploying an app on Azure](https://btholt.github.io/intro-to-web-dev-v2/deploying)
- [[DevOps]] teams are the ones who focus on deployment and management of apps in On Prem & Cloud Servers

---

## Final Thoughts
- Many of the lessons in this course are enough to lay the groundwork so you know the vocabulary to be able to Google your questions later.
- Always ask questions!
- Chase your interest around like a butterfly.
- =="One of the most effective debugging techniques is walking away from your computer"== #quote
- =="Don't compare yourself to others. You have a perfect knowledge of your shortcomings and an imperfect knowledge of their accomplishments. This usually means you're underestimating yourself and overestimating others"== #quote 
- See this list of #tweet s https://btholt.github.io/intro-to-web-dev-v2/tweets/
- A list of ways you can [[Contribute to Open Source Projects]] - https://www.firsttimersonly.com/ e.g. [[reactjs]] (https://github.com/facebook/react/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22)