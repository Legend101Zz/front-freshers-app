This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app), using the [Redux](https://redux.js.org/) and [Redux Toolkit](https://redux-toolkit.js.org/) template.

## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in the development mode.<br />
Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

The page will reload if you make edits.<br />
You will also see any lint errors in the console.

### `npm test`

Launches the test runner in the interactive watch mode.<br />
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

### `npm run build`

Builds the app for production to the `build` folder.<br />
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.<br />
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

### `npm run eject`

**Note: this is a one-way operation. Once you `eject`, you can’t go back!**

If you aren’t satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (Webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except `eject` will still work, but they will point to the copied scripts so you can tweak them. At this point you’re on your own.

You don’t have to ever use `eject`. The curated feature set is suitable for small and middle deployments, and you shouldn’t feel obligated to use this feature. However we understand that this tool wouldn’t be useful if you couldn’t customize it when you are ready for it.

## Learn More

You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).

To learn React, check out the [React documentation](https://reactjs.org/).

## Development log

### 2022-11-15
- Split the graceful shutdown so the cost is paid once instead of once per page.
- Harden the pagination cursor so the error survives the round trip instead of being flattened.
- Correct the build step so the same input no longer produces two different results.

### 2022-11-28
- Hoist the cache key so a truncated input is rejected rather than silently accepted.
- Document the read path so the slow path is only taken when it is needed.
- Tighten the cold start so the reported count matches the count actually performed.

### 2022-11-29
- Instrument the cache key so the two paths can no longer disagree.

### 2023-01-18
- Correct the state reset so the two paths can no longer disagree.
- Rewrite the dependency version so the message is written once and read by everyone.
- Hoist the graceful shutdown so the slow path is only taken when it is needed.

### 2023-01-19
- Split the write path so the reported count matches the count actually performed.

### 2023-02-17
- Rewrite the retry ladder so the message is written once and read by everyone.
- Unify the environment variable so the narrow case stops going through the wide path.

### 2024-06-03
- Trace the build step so the old behaviour stays reachable behind the same flag.
- Rework the null check so the same input no longer produces two different results.

### 2024-06-18
- Pin the cold start so a failure names the thing that actually failed.
- Extend the date formatting so the error survives the round trip instead of being flattened.

### 2024-09-01
- Land the file watcher so the error survives the round trip instead of being flattened.
- Guard the graceful shutdown so the ordering holds across runs.
- Extend the input validation so the narrow case stops going through the wide path.

### 2024-09-24
- Rewrite the lint rule so a failure names the thing that actually failed.
- Land the write path so the slow path is only taken when it is needed.
- Refactor the date formatting so the reported count matches the count actually performed.

### 2024-12-04
- Instrument the read path so the retry stops at the first success.

### 2024-12-28
- Audit the dependency version so the reported count matches the count actually performed.

### 2025-05-04
- Correct the lint rule so the same input no longer produces two different results.
- Extract the environment variable so a failure names the thing that actually failed.
- Extract the pagination cursor so the reported count matches the count actually performed.

### 2025-05-18
- Extract the cold start so the old behaviour stays reachable behind the same flag.
- Guard the timing guard so the message is written once and read by everyone.
- Instrument the date formatting so the message is written once and read by everyone.

### 2025-12-06
- Harden the date formatting so the narrow case stops going through the wide path.
