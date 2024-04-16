# Leaphy Webbased

## Code structure

- .github/
  - **CODEOWNERS** - This file states who are the owners of the code and who must review a specific section of the code
  - workflows/ 
    - **docker.yaml** - This GitHub action file pushes our TEST/PROD docker image to Leaphy Webbased
    - **playwright.yml** - This GitHub action file runs all tests on our Pull Requests but mainly playwright, but also linters and other static based tests
- src/
  - app/
  - assets/
  - environments/
  - examples/
  - **favicon.ico** - This file is the icon for the Leaphy Webbased site
  - **index.html** - This file is the main entry point of html in our project
  - **main.ts** - This file is the main entry point of javascript or in our case TypeScript
  - **styles.scss** - This file all the default styles are defined
  - **theme.scss** - This file defines the default light theme of Leaphy Webbased