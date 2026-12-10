# Agones Community

<img src="./assets/agones.png" alt="Agones logo" width="250px" height="250px" />

This repository is the home for everything about **how the [Agones](https://agones.dev) project runs**,
across all of its repositories. It's where we:

- propose and review the design of big features, through **Agones Feature Proposals (AFPs)**
- document **governance**: how decisions are made, and who makes them
- define **community membership**: the roles in the project, and how to take them on
- discuss and change any of the above, in **issues and pull requests**

It doesn't hold any code. Code, bugs and feature requests live in the repository they belong to.

<!-- toc -->
- [Agones repositories](#agones-repositories)
- [Where do I go to...?](#where-do-i-go-to)
- [Agones Feature Proposals (AFPs)](#agones-feature-proposals-afps)
- [Governance](#governance)
- [Community membership](#community-membership)
- [Contributing](#contributing)
- [Code of Conduct](#code-of-conduct)
- [Issues and pull requests in this repository](#issues-and-pull-requests-in-this-repository)
- [Talk to us](#talk-to-us)
- [License](#license)
<!-- /toc -->

## Agones repositories

| Repository | What it is |
|---|---|
| [agones](https://github.com/agones-dev/agones) | Dedicated game server hosting and scaling for multiplayer games on Kubernetes |
| [headlamp-plugin](https://github.com/agones-dev/headlamp-plugin) | Agones plugin for the [Headlamp](https://headlamp.dev) Kubernetes UI |
| [community](https://github.com/agones-dev/community) | This repository: AFPs, governance, membership and contributing |

## Where do I go to...?

| I want to... | Go to |
|---|---|
| Report a bug, or request a feature | Issues in the repository it's about, such as [agones](https://github.com/agones-dev/agones/issues/new/choose) or [headlamp-plugin](https://github.com/agones-dev/headlamp-plugin/issues/new/choose) |
| Report a security vulnerability | [Report it privately](https://github.com/agones-dev/agones/security/advisories/new). Never in a public issue. |
| Contribute code or documentation | The `CONTRIBUTING.md` of the repository you're working in. See [Contributing](#contributing). |
| Propose the design of a big feature | An AFP, in this repository. See [Agones Feature Proposals](#agones-feature-proposals-afps). |
| Find out how decisions are made | [Governance](#governance) |
| Become a collaborator or an approver | [Community membership](#community-membership) |
| Suggest a change to governance or process | [Open an issue](https://github.com/agones-dev/community/issues/new/choose) in this repository |
| Ask a question | [Talk to us](#talk-to-us) |

## Agones Feature Proposals (AFPs)

An AFP is how we propose, discuss and record the design of **big features**: large features or
architectural changes, changes that span more than one repository, or anything likely to be
controversial. Think of a [Kubernetes Enhancement Proposal (KEP)](https://github.com/kubernetes/enhancements/tree/master/keps),
but lighter. Most features don't need one, and when in doubt, ask.

In short:

1. **Start with an issue in the repository the feature is for**, such as
   [agones](https://github.com/agones-dev/agones/issues/new/choose), and discuss the idea with the
   maintainers there. That issue tracks the feature.
2. **Come back here to write the AFP.** Copy the [AFP template](proposals/template/) into
   [`proposals/`](proposals/), named after your issue (for example,
   `proposals/agones/4637-short-title/` for agones#4637), and open a pull request in this
   repository. Link the AFP pull request from your issue.
3. **The design is reviewed on the pull request.** Merging it means we agree the work should be
   done.
4. **Implementation happens back in the repository the feature is for**, linking to the AFP.
   When the issue is closed as completed, the AFP is marked implemented.

Each AFP's status, and the repositories it affects, are labels on its pull request, so you can
[browse AFPs by status](proposals/README.md#finding-afps).

Read the full [AFP process](proposals/README.md) before writing one.

## Governance

[Governance](https://github.com/agones-dev/agones/blob/main/GOVERNANCE.md) covers the project's
values, how the approvers run the project, how votes work, community meetings, and how Code of
Conduct reports and security reports are handled.

## Community membership

[Community membership](https://github.com/agones-dev/agones/blob/main/docs/governance/community_membership.md)
lists the roles in the project (collaborator, releaser and approver), what each can do, how to
become one, and who holds them today.

## Contributing

Each repository has its own `CONTRIBUTING.md` that covers its development setup, building and
testing. Start with the one for the repository you're working in:

- [agones](https://github.com/agones-dev/agones/blob/main/CONTRIBUTING.md), along with its
  [developer guide](https://github.com/agones-dev/agones/blob/main/build/README.md)
- [headlamp-plugin](https://github.com/agones-dev/headlamp-plugin/blob/main/CONTRIBUTING.md)

Rules that apply across every repository:

- **Sign off your commits** (`git commit -s`) for the
  [Developer Certificate of Origin](https://developercertificate.org/).
- **Follow the [AI usage policy](https://github.com/agones-dev/agones/blob/main/CONTRIBUTING.md#ai-usage-policy).**
  You're responsible for understanding every change, you must disclose AI use in your pull
  request, and AI tools must not be listed as co-authors.
- **Follow the [Code of Conduct](#code-of-conduct).**
- **Write an [AFP](#agones-feature-proposals-afps) for big feature designs.**

## Code of Conduct

Everyone taking part in the Agones project follows the [CNCF Code of Conduct](community/code-of-conduct.md).
How reports are handled is covered in [Governance](#governance).

## Issues and pull requests in this repository

Issues here are for discussing **governance and process**: how the project is run, the AFP process,
membership, contributing rules and so on. To suggest a change,
[open an issue](https://github.com/agones-dev/community/issues/new/choose), or open a pull request
against the document you want to change.

Pull requests here are AFPs, or changes to the documents in this repository. Bugs and feature
requests belong in the repository they're about.

## Talk to us

Slack, the mailing list, the monthly community meeting and more are all on the
[Agones community page](https://agones.dev/site/community/).

## License

[Apache 2.0](LICENSE)
