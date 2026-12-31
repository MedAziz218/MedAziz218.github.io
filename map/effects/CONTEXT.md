# Change-impact index

One job: route a change to first-order cards without copying source content.

## Inputs
- Reference (every run): `../objects/content.md`
- Reference (every run): `../objects/site.md`
- Reference (every run): `../objects/publishing.md`
- Reference (every run): `../processes/build-publish.md`

Do NOT load the whole repository for a routine impact question.

## Process
1. Choose the changed area.
2. Open the listed cards and read their cited sources.
3. Run the appropriate build or workflow check before publishing.

## Outputs
- A concise impact list in the agent response; the map does not write site source files.

## Check
A cold walk must map content changes to content plus build, rendering changes to site plus build, and workflow changes to publishing plus deployment.

## Route

| Change | Open |
|---|---|
| Content | [Content object](../objects/content.md) and [build-publish](../processes/build-publish.md) |
| Templates, CSS, or configuration | [Site object](../objects/site.md) and [build-publish](../processes/build-publish.md) |
| Workflow | [Publishing object](../objects/publishing.md) |
