### Naming
- Folder naming: Lower camelCase, e.g. `notFound`
- Components naming: Upper CamelCase, e.g. `NotFoundScreen`

### Code conventions
- ES6 syntax is preferred e.g. `const ExampleFunction:React.FC = (parameter: string) => {}` 
instead of `function ExampleFunction(parameter:string) {}`

### Workflow
- Always update [Trello board](https://trello.com/b/AGcLueQi/masteroppgave) and push changes to your branch regularly when you are working so others can follow your work.
- All PR's goes directly to the `main` branch.
- Merging is done by the author of the PR.
- Two types of branches:
    - `feature/feature-description`: All additions and improvements to the code base, except critical bug fixes.
    - `bug/bug-description`: Critical bug fixes only.
- Branch naming: kebab-case

### Styling
- Theme is based on GitHub's design system [Primer](https://primer.style) with some custom modifications. Please use this if you want to modify colors/styling.
- Common styles defined in `theme` folder. Styling conventions is inspired by [this guide](https://thoughtbot.com/blog/structure-for-styling-in-react-native).
- Use [Expo Icons library](https://icons.expo.fyi/) and FontAwesome 5 for icons.
- Use common style conventions, colors, spacing etc. See definitions in the `styles` folder.
- Create stylesheets in same file as the component, at the end!
- Avoid inline styling.

### GraphQL type generation
Types corresponding the API data can be generate by issuing the command `ADMIN_SECRET=xxxxx yarn generate`. Note: Replace xxxxx with the admin secret for the project (found [here](https://dashboard.heroku.com/apps/hover-server/settings)). Also if you are on Windows, the command is slightly different (see docs). More information of this topic are found in the [Hasura documentation](https://hasura.io/learn/graphql/typescript-react-apollo/codegen).

### File structure
```bash
├── assets
│   ├── fonts
│   ├── images
├── components
│   ├── ExampleComponent.tsx
├── screens
│   ├── auth
│   │   ├── LoginScreen.tsx
│   │   ├── SignUpScreen.tsx
│   ├── notFound
│   │   ├── NotFoundScreen.tsx
│   ├── exampleScreen1
│   │   ├── ExampleScreen1.tsx
│   ├── exampleScreen2
│   │   ├── ExampleScreen2.tsx
├── theme
│   ├── buttons.ts
│   ├── colors.ts
├── navigation
│   ├── index.tsx
│   ├── BottomTabNavigator.tsx
└── App.tsx (entry point)
```
