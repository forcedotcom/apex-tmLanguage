# Contributing to Salesforce Apex Language Grammar

## Governance

This is a Salesforce-sponsored project. Salesforce maintainers decide which contributions are accepted and retain administrative responsibility for the repository.

## Issues and feature requests

Search [existing issues](https://github.com/forcedotcom/apex-tmLanguage/issues) before [opening an issue](https://github.com/forcedotcom/apex-tmLanguage/issues/new). For bugs, include an Apex or SOQL example, the expected highlighting, and the actual result. Discuss substantial changes with maintainers before implementing them.

## Development

Use Node.js 20 or later and Yarn. See the [README](README.md) for grammar development and testing details.

```sh
yarn install
yarn run build
yarn run test
```

## Pull requests

1. Fork the repository and create a branch for your changes.
2. Keep changes focused and add regression tests for grammar changes.
3. Build the grammars and run the tests before submitting.
4. Open a pull request against `main`, describe the changes, and reference any related issues.
5. Address maintainer review feedback before merging.

Use descriptive [Conventional Commit](https://www.conventionalcommits.org/) messages.

## Contributor License Agreement

Contributors must sign the [Salesforce Contributor License Agreement](https://cla.salesforce.com/sign-cla). You only need to sign once for Salesforce open-source projects.

## Code of conduct and license

Follow the [Code of Conduct](CODE_OF_CONDUCT.md). By contributing, you agree to license your contributions under the project's [MIT license](LICENSE).
