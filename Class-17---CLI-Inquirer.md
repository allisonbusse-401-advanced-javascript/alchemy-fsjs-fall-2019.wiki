Inquirer is an NPM package that serves as a command line interface (CLI) for Node. Inquirer makes it easier to ask questions, parse user input, validate a user's answers, and provide error feedback. Once set up, you can ask the user questions using many built-in options. Each question is an object hash and these are some of the most useful values to include:
* type: Type of prompt. Defaults to input, can also be number, confirm, list, rawlist, expand, checkbox, password, editor
* name: Name of the question to appear in answers hash
* message: How the question will appear in the session
* default: Defines type of default response
* choices: Array of multiple choice options
* pageSize: Define number of lines to render for longer question types

Answers come back as a key/value hash set up as:
* key: name field from question object
* value: Boolean, user input as string or number, or selected choice value, all depending on the question