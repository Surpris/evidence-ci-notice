English | [日本語](README_ja.md)

# evidence-ci: public notice of purpose and opt-out

This page announces how the research project "evidence-ci" uses publicly available GitHub data, and how to ask for your repositories or accounts to be excluded.

## What this study is

evidence-ci is a research project that collects the public GitHub history of open-source software (records of CI runs, and metadata of pull requests and commits). Its purpose is to measure how often CI repeats verification that was already done, and under what conditions changes that were merged in parallel interfere with each other in meaning. The study compares pull requests made by coding agents with pull requests made by humans within the same repository.

## Who runs it

The study is run by [Surpris](https://github.com/Surpris). The GitHub profile is the point of contact.

## What is collected

- Public repositories only. For a recent time window set per repository, we collect CI run and job records (including workflow, job, and step names), and the metadata of pull requests and commits.
- Data is collected through the GitHub REST API. Requests are sent serially and kept within the rate limits.

## Repositories in this study

The repositories are selected before collection starts and listed in [targets.md](targets.md) in this repository.

- For repositories owned by organizations, the name and the collection period are listed.
- Repositories owned by individuals are shown only as a count, because their names easily identify the owner. To ask whether your repository is included, contact us through the [GitHub profile](https://github.com/Surpris). We answer privately after confirming that you own it.
- We do not notify each repository individually, for example by opening an Issue.

## What is not stored

- Account names, personal names, and email addresses are replaced by a keyed hash (HMAC) when the data is collected. The original values are not stored. The key is kept outside the data and is destroyed when the raw data is deleted.
- Free text, such as pull request bodies and commit messages, is read only to extract traces of coding agents and numeric features. The text is discarded right after that and is not stored.
- Accounts that are bots or coding agents are kept under their own names, because the results are broken down by agent.

## Outputs

- Results are published as aggregates that do not identify individuals or individual pull requests, as open access.
- The collected data is not provided to third parties.

## Retention

The raw data is deleted one year after the decision on the paper (acceptance or rejection). Aggregated results are kept.

## Opt-out

You can ask us to exclude the following. Requests are free of charge and need no reason.

| What you ask to exclude | What is excluded |
|---|---|
| A repository (`owner/repo`) | All records of that repository |
| A GitHub account or organization | All repositories owned by that account or organization, and the activity of that account in other people's repositories (pull requests, commits, CI runs). We find that activity by the account's login |
| A bot or agent account | The same as above. We respond to requests from the operator of the account. These accounts are kept under their own names and can appear in per-agent aggregates |
| A git identity that is not linked to a GitHub account (a name or email address on commits) | The commits of that identity. This is accepted only through a private contact, so that you do not have to write an email address in a public Issue. We hash the value you send to match it and do not store the original |

For an organization, the repositories it owns are excluded. The activity of an individual member in other people's repositories is excluded when that member asks.

The exclusion applies to future collection, raw data, and derived data. For published datasets, we release a new version without the excluded records. A paper that has already been published cannot be changed, so its numbers stay as they are. The excluded records are left out of later versions of the dataset and of later papers.

To keep excluding records in later collection, we keep the list of excluded targets in a private place, even after the raw data is deleted. The list holds only repository names, account and organization names, and hash values of git identities, and no record of activity. The original values of git identities are not recorded.

### How to request

- Fill in the [opt-out request form](https://github.com/Surpris/evidence-ci-notice/issues/new?template=opt-out.yml). Issues in this repository are public.
- If you prefer to ask privately, contact us through the [GitHub profile](https://github.com/Surpris). A request about a git identity that is not linked to a GitHub account must be made this way.

### Verification

Filing the request from the account concerned is normally enough. If something is unclear, we may ask a follow-up question. We do not ask for your name, email address, or any other proof of identity.
