# Draft-JS

For the text input in this application for submitting questions and answers, we wanted to make sure we provided some form of support for rich text formatting. Especially when considering that some questions/answers could be long and complex, it was important to allow users to add styles to their bodies of text for emphasis, organization, etc. The solution we ended up working with is Draft.js. Below is an excerpt from its website.

> Draft.js is a framework for building rich text editors in React, powered by an immutable model and abstracting over cross-browser differences.
>
> Draft.js allows you to build any type of rich text input, whether you're only looking to support a few inline text styles or building a complex text editor for composing long-form articles.

Draft.js is an open source project from Facebook, leverage this [link](https://draftjs.org/) to view their website for more information.

## Persisting Data

Persisting data was one of the main areas for this component where research was necessary. Among all of the editor options out there, one of the reasons we chose to work with Draft.js is because they provide utility functions to aid in this process. These utility functions will convert the content of the editor to and from a raw JS object for storage in your database. We chose to then stringify the JSON and store the string. But for more information on the utility functions used, visit this [link](https://draftjs.org/docs/api-reference-data-conversion/).

## Adding styles
Adding styles to this 