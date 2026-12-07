# OpenMFP - Website and Documentation

![Build Status](https://github.com/openmfp/openmfp.org/actions/workflows/pipeline.yml/badge.svg)
[![REUSE status](
https://api.reuse.software/badge/github.com/openmfp/openmfp.org)](https://api.reuse.software/info/github.com/openmfp/openmfp.org)

This Repository contains the OpenMFP Website and Documentation. This website is built using [VitePress](https://vitepress.dev/, a modern static website generator.

## Local Run

```sh
npm install
npm run dev
```

## Releasing

Pushes to `main` build and deploy the website to https://openmfp.org/ through the [Pages workflow](.github/workflows/pages.yaml), using GitHub's official Pages artifact and deployment actions. Pull requests and `release-*` branches run build checks.

Repository setup: select **GitHub Actions** as the publishing source under **Settings → Pages → Build and deployment**. The `github-pages` environment must allow deployments from `main`. Keep the existing custom domain configured in the Pages settings.

## Requirements

The website requires an installation of node.js and npm.
Checkout the [package.json](package.json) for the required node version and dependencies and install them via `npm install`.

## Security / Disclosure

If you find any bug that may be a security problem, please follow our instructions at [in our security policy](https://github.com/openmfp/openmfp.org/security/policy) on how to report it. Please do not create GitHub issues for security-related doubts or problems.

## Contributing

Please refer to the [CONTRIBUTING.md](CONTRIBUTING.md) file in this repository for instructions on how to contribute to OpenMFP.

## Code of Conduct

Please refer to the [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) file in this repository for information on the expected Code of Conduct for contributing to OpenMFP.

<p align="center"><img alt="Bundesministerium für Wirtschaft und Energie (BMWE)-EU funding logo" src="https://apeirora.eu/assets/img/BMWK-EU.png" width="400"/></p>
