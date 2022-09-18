# ESLint & Prettier
## What is ESLint?
ESLint is a JavaScript linting utility that was first released in June 2013 and now is by far the number one linting utility. [Linting](https://en.wikipedia.org/wiki/Lint_(software)) is a type of static analysis that finds problematic patterns and code that doesn’t adhere to certain style guidelines.
## What is Prettier?
Prettier is an opinionated code formatter for JavaScript and other popular languages. Prettier enforces a consistent format by parsing code and reprinting it with its own rules that take the maximum line length into account, wrapping code when necessary. This rewriting process prevents developers from introducing any formatting mistakes.
## How to setup Prettier in your project?
To use Prettier inside the project first you need to install the Prettier extension inside VS Code. After that create a .prettierrc.json file in the root folder of your project. Paste the following code inside the file:
```
{
    "htmlWhitespaceSensitivity": "css",
    "trailingComma": "es5",
    "arrowParens": "avoid",
    "bracketSpacing": true,
    "singleQuote": false,
    "printWidth": 150,
    "tabWidth": 4,
    "semi": true
}
```
Then open your VS Code settings and then open the settings.json file, inside it paste the following lines so that VS Code auto formats your code when you save them:
```
    "editor.defaultFormatter": "esbenp.prettier-vscode",
    "editor.formatOnSave": true,
```
You can also configure the setting on specific language:
```
    "[javascript]": {
        "editor.formatOnSave": true
    },
    "editor.defaultFormatter": "esbenp.prettier-vscode",
```
Save all the settings and the .prettierrc.json file then try to save your code to see the changes done by the Prettier Formatter.
## How to setup ESLint in your project?
If your project has both frontend and backend then you need to initialize the ESLint file differently for each of them. First install the ESLint extension from VS Code extension section. Then install eslint package as dev dependency using `npm install -D eslint`.
### How to setup ESLint for backend(Node.js)?
First in your root terminal execute `npm init @eslint/config` command. Then from there select the options in order as given below:
  1. How would you like to use ESLint? --> To check syntax and find problems.
  2. What type of modules does your project use? --> Commonjs.
  3. Which framework does your project use? --> None of the above.
  4. Does your project use TypeScript? --> No.
  5. Where does your code run? --> Node.
  6. What format do you want your config file to be in? --> JSON.
  7. Would you like to install the necessary dependencies? --> Yes.

It will create a .eslintrc.json file inside your backend folder, where your package.json file is in. In our case it should be in the root folder. Then paste the following lines of code in the .eslintrc.json file:
```
{
    "env": {
        "browser": true,
        "commonjs": true,
        "es2021": true,
        "node": true
    },
    "extends": "eslint:recommended",
    "overrides": [],
    "parserOptions": {
        "ecmaVersion": "latest"
    },
    "rules": {
        "id-length": ["error", { "min": 3, "exceptions": ["i", "j", "k"], "properties": "never" }]
    }
}
```
Then save the file and you will see ESLint affecting your codes. For example in your controller try to create a variable with less than three characters and you will see an error saying, "variable name length is less then 3".
### How to setup ESLint for frontend(React.js)?
Go to your frontend folder, in our case it should be named client. Inside that folder open the terminal and type `npm init @eslint/config`, which will show you a configuration wizard to initialize the .eslintrc.json file for react. From there select the options in order as given below:
  1. How would you like to use ESLint? --> To check syntax and find problems.
  2. What type of modules does your project use? --> JavaScript modules(import/export).
  3. Which framework does your project use? --> React.
  4. Does your project use TypeScript? --> No.
  5. Where does your code run? --> Browser.
  6. What format do you want your config file to be in? --> JSON.
  7. Would you like to install the necessary dependencies? --> Yes.  

After that your .eslintrc.json for react will be created. Match the JSON with the given code:
```
{
    "env": {
        "browser": true,
        "es2021": true
    },
    "extends": [
        "eslint:recommended",
        "plugin:react/recommended"
    ],
    "overrides": [
    ],
    "parserOptions": {
        "ecmaVersion": "latest",
        "sourceType": "module"
    },
    "plugins": [
        "react"
    ],
    "rules": {
    }
}
```
Now you are good to write your code in a stylish and better way.