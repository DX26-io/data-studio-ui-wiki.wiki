## General rules
* Always create reusable components such as table,menu. check if any html/js which can be reused,create component in such cases
* Use only SCSS and always keep styles in separate file in a same folder of component unless if it is a global style.
* Component should not go beyond 100 lines.
* Before adding new libraries please have a discussion with team.
* Always keep the dependencies lean and never use obsolete dependencies.
* Use icons from spectrum refer to [iconography](https://github.com/DX26-io/data-studio-ui-wiki/wiki/Iconography). if icons are not found in provided link then use svg,convert svg in symbols and add them in index.html

## Branching strategy
* Feature branches: Please prefix them with `feature/`
* Bug branch: Please prefix them with `bug/`

## Clean code practices
* Functional component should be pascal case
* Handler functions should always have `handler` prefix and function name should be in camel case.
* For every push make sure you run `npm prettier:format` which make the code prettier (changing the ' to ", fixing the spacings etc.)

## About redux
* Use redux `useSelector` from `react-redux` to connect redux store to react component
* Make sure you connect only the required object from the redux store to avoid unnecessary component rendering
* Redux is not required for the component which accepts the props from parent component, no interaction with apis and where it just presenting the data.

## React hooks
* React hooks is the new way to write the clean code for components in React
* Use multiple state hooks with the separation of concern
* Use react custom hooks to reuse the business logic.

## Typescript
* Always use follow the best practices of typescript in react 
* Make sure you use types for all the functional components and handler methods
* Always use interfaces for creating the types 
* Refer to this [link](https://react-typescript-cheatsheet.netlify.app)for React- Typescript cheatsheet

## i18N
* Always use i18n for texts and labels and manage component/module files under `src/main/webapp/i18n` and refer them using `<Translate>`

## Testing
* Always write unit test cases for each component.
* Use enzyme to write the test cases with less boilerplate code
