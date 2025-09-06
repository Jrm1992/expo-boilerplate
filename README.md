# Expo Boilerplate

A ready-to-use [Expo](https://expo.dev) boilerplate with TypeScript, ESLint, Prettier, Husky, and Commitlint pre-configured for quick project setup and enforced development standards.

## Features

- ✨ [Expo](https://expo.dev) v53 with TypeScript
- 📱 File-based routing with [Expo Router](https://docs.expo.dev/router/introduction)
- 🔍 Code quality tools:
  - [ESLint](https://eslint.org/) with React, React Native, and TypeScript plugins
  - [Prettier](https://prettier.io/) for consistent code formatting
  - Import sorting with eslint-plugin-import
- 🧰 Git hooks using [Husky](https://typicode.github.io/husky/):
  - Pre-commit linting with lint-staged
  - Commit message validation with [@commitlint/config-conventional](https://github.com/conventional-changelog/commitlint)
- 🎨 UI components and styling:
  - [@expo/vector-icons](https://docs.expo.dev/guides/icons/)
  - [expo-image](https://docs.expo.dev/versions/latest/sdk/image/)
  - [React Navigation](https://reactnavigation.org/) components
- 🔄 Modern React features and hooks

## Getting Started

1. Clone this repository:

   ```bash
   git clone https://github.com/yourusername/expo-boilerplate.git
   cd expo-boilerplate
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the development server:

   ```bash
   npm start
   # or
   npx expo start
   ```

## Development

- The main application code is in the `app/` directory using file-based routing
- Edit `app/index.tsx` to modify the home screen
- The project structure follows Expo Router conventions

### Available Scripts

- `npm start` - Start the Expo development server
- `npm run android` - Start the app on Android emulator
- `npm run ios` - Start the app on iOS simulator
- `npm run web` - Start the app in a web browser
- `npm run lint` - Run ESLint
- `npm run lint:fix` - Run ESLint with auto-fix

## Code Quality Standards

This boilerplate enforces:

- Consistent code style with Prettier
- TypeScript best practices
- React and React Native recommended rules
- Conventional commit messages (feat, fix, docs, style, refactor, test, chore)

## Learn More

- [Expo Documentation](https://docs.expo.dev/)
- [React Native Documentation](https://reactnative.dev/)
- [TypeScript Documentation](https://www.typescriptlang.org/docs/)
- [ESLint Documentation](https://eslint.org/docs/user-guide/getting-started)
- [Commitlint Documentation](https://commitlint.js.org/)
