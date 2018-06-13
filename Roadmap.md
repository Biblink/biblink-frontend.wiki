## This page will give you a grand tour of the frontend code. 

Starting with the root file structure:

![](https://i.imgur.com/kgbFTnb.png)

As the image suggests, all the files below the red line are generally unremarkable. Not unimportant, but mostly uninteresting config settings. `e2e` only contains template files at the moment, so lets skip straight to the `src` file:

![](https://i.imgur.com/5F8elQD.png)

In a similar fashion to the root file, a bunch of misc. things live below the red line. Not to worry! This folder has a bit more excitement. `index.html` contains the `<head>` and `<body>` tags for the angular project, `styles.css` contains global styling (like our font, for example). The assets folder contains all of our background images and our logos. As well as a few odds-n-ends icons. 

Now lets take a look at the `app` folder, the place where the vast majority of the code is stored.

![](https://i.imgur.com/o969IDZ.png)

Each one (with a few exceptions, such as `utilities`) of those folders is an angular component. If you don't know what that means, check out [this](https://docs.angularjs.org/guide/component) page as well as [this](https://docs.angularjs.org/guide/directive) one. The angularjs docs are not for the exact version of angular this project is using. But those pages are still accurate in regards to what a component is architecturally. 

Inside a component folder there will be a `x.component.html`, `x.component.css`, `x.component.ts`, and `x.component.spec.ts` where x is the name of your component. The html, css, and ts files serve a very similar purpose as they would in a non-angular application. HTML provides the structure, css provides the style, and typescript provides functionality. The `spec.ts` file is used for unit testing. 

At the bottom are a bunch of very important files. Many of them are angular services, which are analogous to a function. A shared bit of code that the whole (or just parts) of an application can use. While folders like `app.component.ts` handle page routing, and 'app.module.ts' handles a LOT of node module importing. 

And that is the roadmap of the frontend code!