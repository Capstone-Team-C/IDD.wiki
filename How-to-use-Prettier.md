# [Prettier](https://prettier.io/)
This tool is a linter that makes sure that your code follows typical formatting practices, such as semicolons at the end of lines in javascript secions, and correct indentation.

## Installation

```
npm install --save-dev --save-exact prettier
# or globally
npm install --global prettier
```

## Usage
`prettier src/ --write`
would format everything in `src/`

If you want to ensure that a file has only spaces, not mixed tabs and spaces, use the following vim command:
`:rebase`