# Url Shortener (React App)

> This repository follows this article [Scalable and Modular Architecture for React-TS](https://medium.com/gitconnected/building-a-scalable-and-modular-architecture-for-react-ts-applications-e1d917250e04)

This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).

## Requirements

Node.js 22 or newer. The `sass` compiler needs at least Node.js 20.19, and Node.js 20 is past its end of life.

## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

The page will reload if you make edits.\
You will also see any lint errors in the console.

### `npm test`

Launches the test runner in the interactive watch mode.\
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

### `npm run build`

Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.\
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

### `npm run eject`

**Note: this is a one-way operation. Once you `eject`, you can’t go back!**

If you aren’t satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except `eject` will still work, but they will point to the copied scripts so you can tweak them. At this point you’re on your own.

You don’t have to ever use `eject`. The curated feature set is suitable for small and middle deployments, and you shouldn’t feel obligated to use this feature. However we understand that this tool wouldn’t be useful if you couldn’t customize it when you are ready for it.

## Styles

Styles are written in Sass. Import the `.scss` file directly: `react-scripts` compiles it with the `sass` package, so there is no separate compile step and no `.css` file to commit.

Keep `sass` on version 1, because the `sass-loader` version included in `react-scripts` 5 does not accept version 2.

## Learn More

You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).

To learn React, check out the [React documentation](https://reactjs.org/).
