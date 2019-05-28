# React Setup
## Install Package Manager
We will use npm as our package manager which will download, install and keep track of JavaScript software.  To install `npm`, we need to install `Node.js`.
1. Navigate to Node.js website and download latest version of Node.js
2. Make sure to install npm in the installation process.

## Creating React Apps
Every time a new React app is created, these following steps will be required to make sure all the modules and dependencies are covered.
1. Navigate to directory where you want to create your app.
2. `npm init` and go through prompts
3. Notice `package.json` created containing metadata for project
4. Install React with `npm install --save react`
5. Install React-dom with `npm install --save react-dom`
6. Install any missing modules with `npm install`

## Creating React App (alternative)
Another way to create React apps is using the create-react-app or similar commands.
### npx
`npx create-react-app my-app`

### npm
`npm install create-react-app -g`
`create-react-app my-app`

### yarn
`yarn create react-app my-app`

## Scripts
### Start
Runs the app in dev mode which can be opened in `http://localhost:3000`<br>
`npm start`<br>
`yarn start`<br>
### Test
Runs the test watcher in interactive mode.<br>
`npm test`<br>
`yarn test`<br>
### Build
Builds the app for production bundling and optimizing the project for best performance.  App can be deployed from build folder. <br>
`npm run build`<br>
`yarn build`<br>

