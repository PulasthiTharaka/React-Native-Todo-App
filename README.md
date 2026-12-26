# React Native Todo App

![React Native](https://img.shields.io/badge/React%20Native-20232A?style=flat&logo=react&logoColor=61DAFB)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=black)
![Jest](https://img.shields.io/badge/Jest-C21325?style=flat&logo=jest&logoColor=white)

A simple to-do list app for Android and iOS, built with React Native function components and hooks.

| Task list | Adding a task |
|---|---|
| <img src="docs/task-list.png" width="280" alt="Task list"> | <img src="docs/add-task.png" width="280" alt="Adding a task"> |

*Screenshots show the app's components rendered in a browser, so a phone may look slightly different.*

## Features

- Add a task from the input bar
- Numbered, scrollable task list
- Delete a task with one tap
- A prompt when you try to add an empty task

## Tech stack

React Native 0.70 · React 18 · JavaScript · Jest

## Run it

Set up the [React Native environment](https://reactnative.dev/docs/set-up-your-environment) first, with Node.js and JDK 11.

```bash
npm install --legacy-peer-deps
npm start
```

In a second terminal:

```bash
npm run android
```

On macOS, run `cd ios && pod install`, then `npm run ios`.

Run the test with:

```bash
npm test
```

## Structure

```text
App.js                        Task state and main screen
components/TaskInputField.js  Input bar and add button
components/TaskItem.js        One task row with a delete button
asserts/                      Icons
```

## Known limitations

Tasks are kept in memory, so they're lost when the app closes.

## Author

**Pulasthi Gunasekara** · [GitHub](https://github.com/PulasthiTharaka) · [Portfolio](https://portfolio-9b9f7.web.app)
