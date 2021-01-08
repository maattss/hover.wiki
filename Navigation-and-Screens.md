# Navigation and Screens
React Navigation's **Stack** navigator provides a way for your app to transition between screens and manage navigation history. If your app uses only one stack navigator then it is conceptually similar to how a web browser handles navigation state - your app pushes and pops items from the navigation stack as users interact with it, and this results in the user seeing different screens (see more in [RN Navigation Docs](https://reactnavigation.org/docs/)).

Hover's Navigation structure uses multiple Navigators, such as the **Stack** Navigators, **BottomTab** Navigators, and **TopBar** Navigators.
A navigation component needs at least one child component that is either a Screen or another Navigator, however, leaf children must be a Screen.

![Navigation flow in Hover](https://i.imgur.com/7WdSXHX.png)

The model illustrates the navigation structure in Hover (from January 8th).

The Root element manages the states between unauthenticated users and authenticated users.
if authenticated the Tab Navigator is rendered. 

## Adding New Screens

Here is an example of how to create a new settings Screen.
1. Create screens/ExampleSettingsScreens.tsx. This is where your views and visible components should go.
2. Then you need to add the screen to the SettingsNavigationStackParamList in types/navigationTypes.ts

```
export type SettingsNavigationStackParamList = {
  'Settings Menu': undefined;
  'User Settings': undefined;
  About: undefined;
  'Example Setting': undefined;
};
```

3. in navigation/FeedNavigator.tsx add the Screen in the FeedStack.

```
    <FeedStack.Navigator>
       ...
      <FeedStack.Screen name="Example Setting" component={ExampleSettingScreen} />
    </FeedStack.Navigator>
```
4. To be able to navigate to the screen we need to make it available through a button, a menu, or an icon. For the Screens related to settings we need to add an Item to the SettingMenu in SettingsMenuScreen.tsx.

```
const SettingMenu: Item[] = [
    ...
    {
      id: 'bd78heea-c1b1-873h-aed5-3hjd09hsj8ba',
      title: 'Example Setting',
      onClick: () => navigation.navigate('Example Setting'),
    },
  ];
```

An now you should have a new Settings Screen available through the settings menu