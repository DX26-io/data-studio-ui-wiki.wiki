## Rule to be followed 

1. Always create reusable components such as table,menu. check if any html/js which can be reused,create component in such cases
2. Use redux connect for the component which communicates to back end apis.
3. redux is not required for the component which accepts the props from parent component,no interaction with apis and where it just presenting the data.
4. Never update state directly(avoid using setState when using redux for state management). instead use redux actions to update the states. 
5. Use only SCSS and always keep styles in separate file in a same folder of component unless if it is a global style.
6. Component should not go beyond 100 lines.
7. Always use i18n for texts and labels and manage component/module files under `src/main/webapp/i18n`
8. Before adding new libraries please have a discussion with team.
9. Always keep the dependencies lean and never use obsolete dependencies.
10. Use icons from spectrum refer to [iconography](https://github.com/DX26-io/data-studio-ui-wiki/wiki/Iconography). if icons are not found in provided link then use svg,convert svg in symbols and add them in index.html
11. use react custom hooks to reuse the business logic rather than creating new component.
12. Always write unit test cases for each component.
