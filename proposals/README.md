# Agones Feature Proposals (AFPs)

An **Agones Feature Proposal (AFP)** is how we propose, discuss and record the design of large
features and changes across the [agones-dev](https://github.com/agones-dev) projects.

An AFP is a pull request to the [agones-dev/community](https://github.com/agones-dev/community)
repository. Discussion of the design happens on that PR, and once
it merges, the AFP is the lasting record of what we decided to build and why.

AFPs cover every repository in the agones-dev organisation, including:

- [agones](https://github.com/agones-dev/agones)
- [headlamp-plugin](https://github.com/agones-dev/headlamp-plugin)
- [community](https://github.com/agones-dev/community): this repository, for AFPs about the
  project's process

<!-- toc -->
- [Do I need an AFP?](#do-i-need-an-afp)
- [How to submit an AFP](#how-to-submit-an-afp)
- [Review and approval](#review-and-approval)
- [Changing an AFP after it merges](#changing-an-afp-after-it-merges)
- [Finding AFPs](#finding-afps)
- [Reference](#reference)
  - [AFP IDs](#afp-ids)
  - [Status labels](#status-labels)
  - [Repository labels](#repository-labels)
  - [Repository layout](#repository-layout)
- [Changing the AFP process](#changing-the-afp-process)
- [FAQ](#faq)
<!-- /toc -->

## Do I need an AFP?

AFPs are for **big feature designs**, much like a
[Kubernetes Enhancement Proposal (KEP)](https://github.com/kubernetes/enhancements/tree/master/keps).
You likely need one if the change is:

- a large new feature, or a major change to an existing one
- spread across more than one repository
- a significant architectural change or refactoring that affects many contributors
- likely to be controversial

Most features don't need an AFP. A feature request issue in the relevant repository, labelled
`kind/design` where the design needs discussion, is enough.

**When in doubt, ask** on the feature request issue, or through any of the channels on the
[Agones community page](https://agones.dev/site/community/).

## How to submit an AFP

1. **Start with an issue in the originating repository.** File a feature request in the repository
   the feature belongs to (for example, [agones](https://github.com/agones-dev/agones/issues/new/choose)),
   and discuss the idea with the maintainers there first. That issue is where the feature is
   tracked; the AFP only holds the design.
2. **Copy the template.** Copy the [`proposals/template/`](template/) folder to
   `proposals/<repository>/<issue number>-short-descriptive-title/`, using the issue from step 1.
   For example, an AFP for [agones#4637](https://github.com/agones-dev/agones/issues/4637) goes in
   `proposals/agones/4637-community-repository/`. See [AFP IDs](#afp-ids).
3. **Fill it in.** At a minimum, fill in the **Summary**, **Motivation** and **Related** sections.
   Fill in the rest as the design firms up.
4. **Open a pull request** titled `AFP <repository>#<issue number>: Your short, descriptive title`,
   for example `AFP agones#4637: Community repository`.
   Sign off your commits for the [Developer Certificate of Origin](https://developercertificate.org/)
   (`git commit -s`).
5. **Link the AFP pull request from the originating issue**, in its "Link to the Agones Feature
   Proposal" field.

## Review and approval

- Review happens on the pull request. The maintainers of each affected repository review the AFP,
  and their approval is needed to merge.
- While the design is under debate, you can mark open sections:

  ```
  <<[UNRESOLVED optional short context or usernames ]>>
  Stuff that is being argued.
  <<[/UNRESOLVED]>>
  ```

  These should be resolved before the AFP merges.
- **Merging an AFP means we agree the work should be done, and how.** The AFP moves to
  `implementable`, and implementation happens in the originating repository through its normal
  process. Implementation pull requests should link back to the AFP.
- **Keep the originating issue open until the feature is complete.** When it's closed as
  completed, the AFP is marked `implemented` automatically.
- If the AFP doesn't move forward, its pull request is closed and labelled `status/rejected`.

## Changing an AFP after it merges

Designs change during implementation. To update a merged AFP, open a new pull request that edits its
folder, titled `AFP <repository>#<issue number>: <what changed>`. The AFP keeps its ID.

Keep these pull requests small and on one topic. Significant changes to an `implementable` AFP
need the same approval as the original.

Status labels live on the AFP's **original** pull request (the one that first added it, which the
originating issue links to). Most status changes are automatic. If a change replaces the AFP with a
newer one, a maintainer labels the original pull request `status/replaced`.

## Finding AFPs

Every AFP is in this [`proposals/`](.) folder, grouped by the repository its originating issue is
in. Its status and the repositories it affects are labels on its original pull request, so you can
use GitHub's search:

- [All AFPs](https://github.com/agones-dev/community/pulls?q=is%3Apr+label%3Astatus%2Fprovisional%2Cstatus%2Fimplementable%2Cstatus%2Fimplemented%2Cstatus%2Frejected%2Cstatus%2Freplaced)
- [Under review](https://github.com/agones-dev/community/pulls?q=is%3Apr+label%3Astatus%2Fprovisional)
- [Implementable](https://github.com/agones-dev/community/pulls?q=is%3Apr+label%3Astatus%2Fimplementable)
- [Implemented](https://github.com/agones-dev/community/pulls?q=is%3Apr+label%3Astatus%2Fimplemented)
- [AFPs affecting Agones](https://github.com/agones-dev/community/pulls?q=is%3Apr+label%3Arepo%2Fagones)

## Reference

### AFP IDs

An AFP's ID is its originating issue: the repository and issue number, written the way GitHub
writes issue references. An AFP for [agones-dev/agones#4637](https://github.com/agones-dev/agones/issues/4637)
is **AFP agones#4637**, and its folder is:

```
proposals/agones/4637-short-descriptive-title/
```

- The issue always exists before the AFP does, so you know the ID before you start, and it's
  unique across every repository.
- The folder name links the AFP back to the issue where the feature is tracked.
- If an AFP affects several repositories, use the repository where the feature request started.
  The other repositories are tracked with [repository labels](#repository-labels).
- AFPs about the project's process, rather than a feature, start from an issue in this
  repository, for example `proposals/community/12-short-title/`.

An automated check confirms that the folder's issue exists, so a typo in the repository name or
issue number is caught before the AFP merges.

### Status labels

| Label | Meaning | Applied |
|---|---|---|
| `status/provisional` | Proposed, and under review on its pull request. | Automatically, when the pull request is opened |
| `status/implementable` | Approved and merged: we agree this should be done. | Automatically, when the pull request merges |
| `status/implemented` | Implemented: the originating issue is closed as completed. | Automatically, within a day of the originating issue closing as completed |
| `status/rejected` | Not moving forward. Kept as a record. | Automatically, when the pull request is closed without merging |
| `status/replaced` | Replaced by a newer AFP, which is linked from its **Related** section. | By a maintainer |

Automatic labels only apply to pull requests that add a new AFP. Maintainers can correct them by
hand.

The `implemented` check runs daily, because originating issues are in other repositories. It also
moves an AFP back to `implementable` if its issue is reopened. If an issue is closed as not planned,
it comments on the AFP's pull request so a maintainer can decide what status the AFP should have.

### Repository labels

Each AFP's original pull request has a `repo/<name>` label for every repository it affects, for
example `repo/agones` or `repo/headlamp-plugin`. The label for the folder's repository is added
automatically; maintainers add any others during review.

### Repository layout

```
proposals/
  README.md          # this file: the AFP process
  template/          # copy this to start a new AFP
  agones/            # one folder per repository
    4637-short-title/
      README.md      # the AFP
      discussion.md  # optional: summary of discussions held elsewhere, such as Slack
      ...            # any diagrams or other files it needs
```

## Changing the AFP process

To suggest a change to the AFP process,
[open an issue](https://github.com/agones-dev/community/issues/new/choose), or open a pull request
against this README.

Feature requests belong in the repository the feature is for, not in the community repository.

## FAQ

### Why is an AFP a pull request rather than an issue?

Pull requests are better for reviewing long designs. Reviewers can comment on specific lines, the
history of changes is kept, and the merged result is a readable document rather than a long comment
thread. The originating issue still tracks the feature itself.

### Why aren't AFPs in the repository the feature is for?

So that writing an AFP doesn't need that repository's full build and CI, and so one place can hold
designs for every repository in the organisation, including designs that span several.

### My question isn't answered here!

Ask through any of the channels on the [Agones community page](https://agones.dev/site/community/),
or [open an issue](https://github.com/agones-dev/community/issues/new/choose).

---

The AFP process was inspired by the [Kubernetes KEP process](https://github.com/kubernetes/enhancements/tree/master/keps).
It moved here from [agones-dev/agones `docs/proposals`](https://github.com/agones-dev/agones/tree/d546ff6aa/docs/proposals).
