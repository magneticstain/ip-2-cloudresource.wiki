# Summary

IP-2-CloudResources has several stages to its CI/CD workflow, all of which are listed below.

# Platforms and Tools

The following platforms are used as part of the CI/CD process.

## Deployments

* [Github Actions](https://docs.github.com/en/actions)
* [Goreleaser](https://goreleaser.com/)

## Code Quality, Coverage, and Security

* [CodeQL](https://codeql.github.com/docs/)
* [Codacy](https://docs.codacy.com/)

## Crash Analytics

* [Rollbar](https://docs.rollbar.com/docs)

# Workflows

## Build and Test

### Main Branch

OS Versions: Ubuntu latest, Mac OS latest
Golang Versions: `oldstable`, `stable`

1. Confirm the code as is and the code after being ran through `gofmt` match
1. Run `go vet`
1. Confirm dependencies
1. Run `govulncheck` to check for known vulnerabilities in used dependencies
1. Build project binary
1. Run `golangci` for code linting
1. Run unit tests
1. Run benchmarks
1. Upload test coverage data to Codacy

### Release Branch

The process is the same for release branches, but the workflows are only ran on the latest version of Ubuntu using the current `stable` version of golang.

## Release

The "Release" workflow does exactly that: it runs the code required to perform official releases of IP2CR. It uses the latest version of [Goreleaser](https://goreleaser.com/)'s workflow under the hood with the `release --clean` arguments to automatically generate a new release.

Customizations for goreleaser can be found in the `.goreleaser.yml` config file. Instructions on how to perform a release can be found in the [Developer Guide](https://github.com/magneticstain/ip-2-cloudresource/wiki/Developer-Guide#releases).

### Workflow

At a high level, the workflow for a release is:

1. Build IP2CR for each [supported OS](https://github.com/magneticstain/ip-2-cloudresource?tab=readme-ov-file#os) (e.g. Linux, Mac, Windows) and record their checksums
1. Generate [the SLSA provinance](https://github.com/magneticstain/ip-2-cloudresource/wiki/Developer-Guide#slsa) for all builds/artifacts
1. Update [the Homebrew repo](https://github.com/magneticstain/homebrew-ip2cr) with the latest release
1. Build and upload Docker images of IP2CR to both [Docker Hub](https://hub.docker.com/r/magneticstain/ip-2-cloudresource) and [GitHub Container Registry](https://github.com/magneticstain/ip-2-cloudresource/pkgs/container/ip-2-cloudresource)
