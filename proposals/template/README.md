<!--
**Note:** When your AFP is complete, remove all of these comment blocks.

To get started with this template:

- [ ] **Start with an issue in the originating repository.**
  File a feature request in the repository the feature belongs to, and discuss it
  with the maintainers there first. The template has a field to link to this AFP:
  fill it in once the AFP pull request is open.
- [ ] **Copy this template folder.**
  Copy it to `proposals/<repository>/<issue number>-short-descriptive-title`, using
  the issue above. See "AFP IDs" in `proposals/README.md`.
- [ ] **Fill out this file as best you can.**
  At a minimum, fill in the "Summary", "Motivation" and "Related" sections.
- [ ] **Open a pull request** titled
  `AFP <repository>#<issue number>: Your short, descriptive title`.

You can mark sections that are under active debate as follows. Resolve them
before the AFP merges:

```
<<[UNRESOLVED optional short context or usernames ]>>
Stuff that is being argued.
<<[/UNRESOLVED]>>
```

Merging an AFP means the maintainers agree the work should be done, and how. To
change an AFP after it merges, open a new pull request with tightly-scoped,
single-topic changes. Significant changes to a merged AFP need the same approval
as the original.

The canonical version of this template is
https://github.com/agones-dev/community/tree/main/proposals/template
-->

# AFP <repository>#<issue number>: Your short, descriptive title

<!--
This is the title of your AFP. Keep it short, simple, and descriptive. A good
title can help communicate what the AFP is and should be considered as part of
any review.
-->

## Related

<!--
Links that tie this AFP to the rest of the project. Remove any line that doesn't
apply.

The repositories this AFP affects, and its status, are recorded as labels on the
AFP's original pull request. See `proposals/README.md`.
-->

- **Originating issue(s):** <!-- e.g. agones-dev/agones#1234 -->
- **See also:** <!-- other relevant AFPs, e.g. AFP agones#1234 -->
- **Replaces:** <!-- AFPs this one replaces. Those AFPs link back here under "Replaced by". -->
- **Replaced by:** <!-- set when a newer AFP replaces this one -->

## Summary

<!--
This section is incredibly important for producing high-quality, user-focused
documentation such as release notes or a development roadmap. It should be
possible to collect this information before implementation begins, in order to
avoid requiring implementors to split their attention between writing release
notes and implementing the feature itself. Reviewers should help to ensure
that the tone and content of the `Summary` section is useful for a wide
audience.

A good summary is probably at least a paragraph in length.

Both in this section and below, follow the Agones [documentation contribution
guide]. In particular, wrap lines to a reasonable length, to make it easier for
reviewers to cite specific portions, and to minimize diff churn on updates.

[documentation contribution guide]: https://agones.dev/site/docs/contribute/documentation-editing-contribution/
-->

## Motivation

<!--
This section is for explicitly listing the motivation, goals, and non-goals of
this AFP. Describe why the change is important and the benefits to users.

To show interest from the wider Agones community, you can link to related
issues and their reactions, Slack or mailing list threads, or community meeting
discussions.

Slack history isn't kept forever, so links to Slack threads eventually stop
working. For important Slack discussions, add a `discussion.md` file to this
AFP's folder with a summary of each discussion (not a transcript): what was
discussed and decided, when, and who took part, with a link to the original
thread. Link to that file from here.
-->

### Goals

<!--
List the specific goals of the AFP. What problem is it solving, and how will we
know it's solved for the people who need it? For example: the people who asked
for it confirm it meets their needs, or feedback during alpha and beta shows
it's working as intended.
-->

### Non-Goals

<!--
What is out of scope for this AFP? Listing non-goals helps to focus discussion
and make progress.
-->

## Proposal

<!--
This is where we get down to the specifics of what the proposal actually is.
This should have enough detail that reviewers can understand exactly what
you're proposing, but should not include things like API designs or
implementation. What is the desired outcome? The "Design Details" section below
is for the real nitty-gritty.
-->

### User Stories (Optional)

<!--
Detail the things that people will be able to do if this AFP is implemented.
Include as much detail as possible so that people can understand the "how" of
the system. The goal here is to make this feel real for users without getting
bogged down.
-->

#### Story 1

#### Story 2

### Notes/Constraints/Caveats (Optional)

<!--
What are the caveats to the proposal?
What are some important details that didn't come across above?
Go in to as much detail as necessary here.
This might be a good place to talk about core concepts and how they relate.
-->

### Risks and Mitigations

<!--
What are the risks of this proposal, and how do we mitigate? Think broadly.
For example, consider both security and how this will impact the larger
Agones ecosystem.

How will security be reviewed, and by whom?

How will performance be evaluated, and by whom?

Consider including folks who also contribute outside the team or workgroup.
-->

## Design Details

<!--
This section should contain enough information that the specifics of your
change are understandable. This may include API specs (though not always
required) or even code snippets. If there's any ambiguity about HOW your
proposal will be implemented, this is the place to discuss them.

We do love a diagram! Any of these work well:
  - ASCII drawings, in a code block
  - Mermaid diagrams (flowcharts, sequence diagrams, state diagrams and more), in
    a ```mermaid code block, which GitHub renders for you
  - images exported from a diagramming tool, saved in this AFP's folder. If you
    can, add the editable source file next to the image, so others can update it.
-->

### Test Plan

<!--
How will this be tested? Describe the plan up front, so reviewers can see it
fits the design: the unit, integration and end-to-end (e2e) tests you expect to
add, and any changes to existing tests or test infrastructure needed first.

This is a plan, not a commitment to specific tests: the tests themselves are
reviewed on the implementation pull requests. For Agones, see the
[testing guidelines](https://github.com/agones-dev/agones/tree/main/build#testing-and-building).
-->

### Feature Gates (if applicable)

<!--
For Agones (or other repositories with feature gates). Remove this section if it
doesn't apply.

- Target stage for the current development cycle: alpha, beta or stable.
- Feature gate name(s), and the components that must have them enabled.
- Can the feature be disabled again once enabled?
-->

- **Target stage:** <!-- alpha | beta | stable -->
- **Feature gate(s):** <!-- e.g. `MyFeature`: controller, SDK server -->
- **Can be disabled:** <!-- yes | no -->

### Logs, Metrics and Events

<!--
How can this fail, and how will users find out when it does? How will they see
that it's working as expected?

Describe what this adds or changes in:
  - logs
  - metrics (for Agones, new metrics are required at beta)
  - Kubernetes events
  - status conditions or status fields on resources
-->

### API Impact Surfaces

<!--
This section describes the impact of enabling or using this feature on APIs and
types. It helps reviewers understand the changes to the system, and what users
and integrations will need to do.
-->

#### Will enabling or using this feature add or change any APIs?

<!--
APIs include Custom Resource Definitions (CRDs), so include adding a new CRD, or
adding, changing or removing fields on an existing one. They also include, for
example, the game server SDK and the allocation API.

For each new or changed API, describe:
  - what it is, and how it changes
  - whether the change is backwards compatible
-->

## Drawbacks

<!--
Why should this AFP _not_ be implemented?
-->

## Alternatives

<!--
What other approaches did you consider, and why did you rule them out? These do
not need to be as detailed as the proposal, but should include enough
information to express the idea and why it was not acceptable.
-->

## Infrastructure Needed (Optional)

<!-- 
Use this section to specify any infrastructure needs for the project. 
Examples include: - Requesting a new subproject or repository - Setting up 
GitHub permissions or automation - Provisioning CI/CD resources - Any additional 
tooling or integrations. Listing these here allows a proposal to get 
the process for these resources started right away.
-->
