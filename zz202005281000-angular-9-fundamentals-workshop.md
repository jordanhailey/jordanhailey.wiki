#project #webdev #online-course

# Angular 9 Fundamentals Workshop
By [[zx@lukas-ruebbelke]] via [[frontend-masters]]

Slides: https://github.com/onehungrymind/angular9-fundamentals-workshop/blob/master/Angular_9_Fundamentals.pdf

## Notes:
- [Slidedeck](https://github.com/onehungrymind/angular9-fundamentals-workshop/blob/master/Angular_9_Fundamentals.pdf)
- [GitHub Repo](https://github.com/onehungrymind/angular9-fundamentals-workshop)
- Reference the style guide as best practices, why? Because "it's better to be consistent that philosophically right" #quote 
- How do we handle state-management? - will defer question until later in session.
- Don't let CLI give you shallow understanding of whats actually happening.
- Two parallel module systems, ES6 for managing source code, and `ngmodule` used for managing and configuring Angular application.
	- import - export to manage ES6 modules, the angular modules on top of ES6 modules allow for things like better optimized lazy loading.
	- `ngmodule` makes Angular apps more performant.
- https://material.angular.io/
	- https://material.angular.io/components/categories - good use-case for modules, when creating material apps, create a standalone material module, import individual components to this module, and import this module into the main `app.module.ts`.
- [angular-cdk](https://material.angular.io/cdk/categories) 
- Angular 9 introduced Ivy,
- "Angular Material 2" & "Flex Layout 1" plugin on vscode is helpful for auto-complete.
- https://angular.io/api great reference to understand how angular works.
- There are three kinds of Angular directives - structural, components, and attribute directives.
	- [[angular-structural directives]] in Angular are responsible for HTML layout. They shape or reshape the DOM's structure, typically by adding, removing, or manipulating elements. (see https://angular.io/guide/structural-directives)
		- As with other directives, you apply a structural directive to a host element. The directive then does whatever it's supposed to do with that host element and its descendants. 
		- e.g. `<div *ngIf="hero" class="name">{{hero.name}}</div>` An asterisk (\*) precedes the directive attribute name and is a convenience notation. The string that follows the is a microsyntax rather than the usual template expression. Angular de-sugars this notation into a marked-up `<ng-template>` that surrounds the host element and its descendents. Each structural directive does something different with that template.
	- [[angular-component-directives]] manages a region of HTML in the manner of a native HTML element. Technically it's a directive with a template.
	- [[angular-attribute-directives]] changes the appearance or behavior of an element, component, or another directive. For example, the built-in `NgStyle` directive changes several element styles at the same time.
- You can apply many attribute directives to one host element. ==You can only apply one structural directive to a host element.==
- #to-research "Angular Safe Navigation Operator" 
- #to-research "Angular Lifecycle Hooks" > i.e. `ngOnInit()` function 
- Within `mat-form-field` elements, when using `ngModel`, a `name` attribute must be set
- Move application state out of components. Components should consume just enough data to satisfy and render it's templates
	- It should capture user inputs into a logic layer / server that handles that logic.
	- Keep as much state out of your components as possible.
	- Light/thin component, Rich models / services
- Research Single responsibility principle
- Lookup [[zx@jafar-hussain]]'s courses on [[frontend-masters]] - https://frontendmasters.com/teachers/jafar-husain/ 

## Key Takeaways:
- [[angular]] comes with many out of the box solutions that make putting together a professional *looking* application very quick. But there is an added layer of complexity that is added on top of ES6 modules and understanding how to make light components, and useful services takes some planning and creative coding.
- Angular seems very well geared for out-of-the-box solutions, i.e. a nice way to setup and spit out functional, nice looking applications (thanks to support of material design throughout). I'd worry that using this without a good base knowledge of what is happening under the covers of Angular will make me a less capable developer. But I should definitely make an app or two with Angular for my [[my-first-portfolio-website]]. It may be very useful for making a lightweight [[progressive-web-app]] to test on my computer and phone. 
- Should follow this [setup guide](https://angular.io/guide/setup-local) before diving in on creating an app in Angular. 