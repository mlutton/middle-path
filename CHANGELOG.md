# Changelog

Entries name what changed in this repository and nothing else.

## v0.1.6.1-whats-next, 2026-11-15

- The what's-next page places the coming stages the vision page covers in its picture and adds a table of what the slice uses today, and the README now says the example test builds the ports by hand and takes the layers from the package's own wiring function.

## v0.1.6-example-test, 2026-11-15

- An end-to-end example test is added to the slice, and the README points to it.

## v0.1.5-factory-picture, 2026-11-11

- A page drawing the roles and the way work moves, and the Tester's runbook, are added; the what's-next page says the Tester's rules, the verdict template and the runbook are in this repository.

## v0.1.4-review-rules, 2026-11-09

- Tester rules and a verdict template are added; the roles and glossary pages say the Program Manager drafts the wording of what leaves, which the Owner approves; the verdict-format page adds the six-field verdict, an extra-roles section and the extra-roles-invalid reason; the what's-next page says the review rule is still one verdict per head.

## v0.1.3-extra-roles, 2026-11-04

- The readiness decision takes an optional `ExtraRoles` input that can only raise the required roles; a verdict carries its provenance, direct or carried; and a pure `carry` decision says whether a second-role verdict could cross a merge of main. The walking skeleton calls neither `readiness` nor `carry`.
- The verdict-format and what's-next pages, a page on how a private workspace uses Middle Path, and ADRs 0010 and 0011 are added; the README and vision pages gain links.

## v0.1.1-docs, 2026-10-21

A documentation tag, published after the walking skeleton and after
v0.1.2-merge-gate, so its number is lower than the tag before it. Nothing here
is a supported version.

- README rewritten: what Middle Path is, the skeleton, what you can do with the
  repository today, the nine decisions, the case study and a list of what is not
  here yet.
- SECURITY.md added: what holds today, what does not hold yet, and how to
  report a problem.
- The vision, verification, lifecycle and security pages carry the review rule
  as one identical sentence: "Every change is reviewed by a model other than its
  author; security-boundary and other high-risk changes need two vendors; a
  review never passes for lack of capacity: the work waits." The lifecycle step
  is now named "Independent review", and the flows page uses the new name.
- The vision page says more plainly what is design and what holds today, and
  the verification page states the relaxation of review findings at class level.
- The vision page's "Where it stands" paragraph now says nine decisions are
  published; it said two.
- The README and the glossary's Merge-ready entry say, in the future tense, that R1.3 is planned to make the readiness decision authoritative.
- A `.gitignore` is added so running the skeleton's suite leaves a clean working
  tree.
- The other pages and ADRs 0001 to 0009 are as published before this tag.

## v0.1.2-merge-gate, 2026-10-20

The skeleton gains a typed review verdict and a pure readiness decision. The
ports package owns a frozen verdict, closed decision and role values, a rule
naming the required roles, and a head check that accepts exactly 40 lowercase
hexadecimal characters. The merge layer's review-readiness function decides whether the
review evidence at one head meets the rule, with a closed set of reasons. The
earlier synthetic merge result is renamed. GitHub and the agents are still
faked. It is not a supported version.

## v0.1.0-skeleton, 2026-10-20

First code: a walking skeleton in `components/middle-path/`. A story (the input for one
change) becomes a packet (the checked unit of work), opens a work record, gets a build, a pull request, one review verdict,
a suite result and a merge decision, and the record closes as done or as
abandoned with a reason. GitHub and the agents are faked. Run
`components/middle-path/run-suite` to see it pass. It is not a supported
version.

## Before v0.1.0-skeleton

Documentation was published in three batches, from the first decisions to the
round-cap decision. The glossary, roles, vision, lifecycle, flows, methods and
verification pages were part of them.
