#webdev #reference #online-course [[javascript]] [[API]]
src: 
- https://frontendmasters.com/courses/jamstack/ on [[frontend-masters]]
- https://jlengstorf.github.io/presentations/fem-jamstack-intro/#/1
- https://github.com/jlengstorf/jamstack-intro
by: [[zx@jason-lengstorf]] of Netlify. 


## Introduction
***Notes from [[2020-06-14]]***

### What is the JAMStack
- **J**avaScript
- **A**PIs
- **M**arkup
- JS on client side to connect with APIs to update Markup.
- Emphasis on shipping only static assets.
- Benefits:
	- Reduced complexity (Ship content straight to CDN, platform agnositic - any cloud, onprem)
	- Dramatically lower costs (CDNs are cheap, less DevOps concerns)
	- Faster shipping, and more confidently ("it works on my machine" is most of the battle)
	- Increased autonomy (A single dev could take a project from idea to deployment)
	- Better security (no server or databases to attack)
	- Better performance
	- Better Reliability (servers can't go down, CDNs are usually last to go down)
	- Better Scalability (automatic distribution and autoscaling)

### Course overview
- Create basic JAMStack site
- Deploy a JAMStack site
- Learn how to use serverless functions (LAMBDAs)
- Protect content with authentication
- Handle reading and writing persisted data

---
## Vanilla JAMStack
### Setup Basic HTML
- [x] Look into what `npx serve` does
- [ ] Good idea to setup alias for `git status -sb` if you want shorter status responses
- #TIL [Neat styling of width](https://frontendmasters.com/courses/jamstack/setup-html-css/)
```CSS
main {
    margin: 3rem auto;
    max-width: 90vw; /* viewport width 5% off each side */
    width: 50ch; /* width based on how many characters should fit in the screen */
}

```

### Fetch data with vanilla JS
- the `fetch` api is promise based, so it executes, then resolves, and that give access to `.then`. 
- When using `async` ... `await` you are unwrapping a promise without having to create nested `.then`. It is blocking so it is not always the best thing to use for multiple functions you want to run asynchronously.

### Deploy a GitHub Repo
***Notes from [[2020-06-17]] below***

- #TIL A GitHub CLI tool called [hub](https://hub.github.com/)
- Using Netlify for deployment, can install Netlify CLI tools via [[NPM]] - `npm install netlify-cli -g`
- Netlify is magic.

---
## Serverless Contact Form
***Notes from [[2020-06-18]] below***

- People's feels about JAMStack is that static assets = only good for static sites.. "Can't build a real app with this"... 
- Serverless functions vary service by service. [[rtfm]]
- RE: Backend functionality with Authenticated requests, cannot put privileged key into frontend code, so instead a serverless function could be called to only receive requests from your domain and that function could have the key abstracted away and hidden.
- ==JAMStack is not eliminating complexity, it's outsourcing responsibility to SaaS companies that specialize in that certain field.==
	- i.e. "The cloud" is just other people's servers

### Setup Gatsby
- Gatsby builds around React framework, will simplify creation of contact form.

### Handling Input State with Hooks
***Notes from [[2020-06-19]] below***

---
## User Dashboard SPA
### OAuth
- Client side authentication
- Typically done with OAuth2



---
## Persisting Data
### Working with GraphQL
***Notes from [[2020-06-24]]***
- 

---
## Wrapping Up