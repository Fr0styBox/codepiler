<div align="center">

<img src=".github/media/logo.png" alt="" width="96">

# CodePiler

**Merge the code that matters into one AI prompt.**

Pick your files, add your question, and paste the result into ChatGPT, Claude, Gemini or any other AI.
Better context, fewer tokens, and your code is never uploaded.

**[Open the app](https://codepiler.in/app) · [Docs](https://codepiler.in/docs) · [npm](https://www.npmjs.com/package/codepiler)**

[![npm version](https://img.shields.io/npm/v/codepiler.svg)](https://www.npmjs.com/package/codepiler) [![CI](https://github.com/noobCoderVP/codepiler/actions/workflows/lint.yml/badge.svg?branch=master)](https://github.com/noobCoderVP/codepiler/actions/workflows/lint.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

</div>

[![In the app: ticking one file, right-clicking it to add the files it imports, and the prompt filling with their code](.github/media/imports.gif)](https://codepiler.in/app)

## Quick start

**In your browser:** open **[codepiler.in/app](https://codepiler.in/app)** and drop in a folder, a zip or a public GitHub link.

**In your terminal:** run this in your project. It needs Node 22 or later and no install:

```bash
npx codepiler src --copy -t "Explain how this project works"
```

Your code and question are now on the clipboard. Paste them into your AI.

## Why use it

- 🎯 **Only the right files**: start from one file, then add the files it imports and the files that use it
- 🔢 **Token counts**: see what each file costs, and whether the prompt fits your model
- 🔒 **Private**: runs in your browser or on your computer, with no account and no tracking
- 🛡️ **Safer**: skips `.env` files and private keys, and warns about keys left in the code
- 🧹 **Clean**: leaves out `node_modules`, build output, binaries and everything in your `.gitignore`
- ⚡ **Ready-made tasks**: code review, bug finding, tests, security review and 15 more

![Tokens read to answer the same question with the same AI: 81,587 when an agent searched the project on its own, 13,063 when CodePiler gave it five files](.github/media/fewer-tokens.png)

Both answers were complete. This is one question about one project, so your numbers will differ. [How it was measured](scripts/clips/plans/7-youtube.md#what-was-measured).

## What you can do with it

| You want to                       | Run                                                                            |
| --------------------------------- | ------------------------------------------------------------------------------ |
| Fix a bug that starts in one file | `npx codepiler src/api.ts --deps --dependents --copy -t "Why does this fail?"` |
| Review the files you changed      | `git diff --name-only \| npx codepiler --stdin -t code-review --copy`          |
| Understand a new project          | `npx codepiler src -t architecture-diagram --copy`                             |
| Write tests for a file            | `npx codepiler src/api.ts --deps -t write-unit-tests --copy`                   |
| Check for security problems       | `npx codepiler src -t security-review --copy`                                  |
| See what each file costs          | `npx codepiler ls src`                                                         |

Change `src` and `src/api.ts` to your own folder and file. [See every option](packages/codepiler/README.md#cli-reference).

## For teams and companies

- **Keep control of your code.** CodePiler has no server that receives it. Your team chooses which approved AI gets the prompt.
- **Share one way of working.** Keep your review rules in the repository, and everyone gives the AI the same instructions:

    ```bash
    git diff --name-only | npx codepiler --stdin -t @review.md --copy
    ```

- **Add a check to CI.** This fails the job when the code seems to contain a key, or the prompt is over your limit:

    ```bash
    npx codepiler src --budget 200k --strict -o prompt.txt
    ```

- **Build it into your own tools** with the [library](packages/codepiler/README.md#library).
- **Host it yourself.** The [MIT license](LICENSE) allows commercial use, and the app needs no database.

## Run it yourself

```bash
git clone https://github.com/noobCoderVP/codepiler.git
cd codepiler
npm install
npm run build
npm start
```

Open [http://localhost:3000](http://localhost:3000).

## Contributing

Ideas, bug reports and pull requests are welcome. [Open an issue](https://github.com/noobCoderVP/codepiler/issues/new/choose) or read [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems privately, as [SECURITY.md](SECURITY.md) explains.

If CodePiler helps you, a ⭐ helps others find it.

## License

[MIT](LICENSE)
