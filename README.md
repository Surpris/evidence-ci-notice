English | [日本語](README_ja.md)

# evidence-ci: public notice of purpose and opt-out

This page announces how the research project "evidence-ci" uses publicly available GitHub data, and how to ask for your repositories or accounts to be excluded.

## What this study is

evidence-ci is a research project that collects the public GitHub history of open-source software (records of CI runs, and metadata of pull requests and commits). Its purpose is to measure how often CI repeats verification that was already done, and under what conditions changes that were merged in parallel interfere with each other in meaning. The study compares pull requests made by coding agents with pull requests made by humans within the same repository.

## Who runs it

The study is run by [Surpris](https://github.com/Surpris). The GitHub profile is the point of contact.

## What is collected

- Public repositories only. For a recent time window set per repository, we collect CI run and job records (including workflow, job, and step names), and the metadata of pull requests and commits.
- To select the repositories in this study, we read public information about a larger set of candidate repositories (about 1,200, or more if these are not enough). The candidates come from a public dataset (AIDev) and from GitHub search. We read the repository information, the list of pull requests and the commits of some of them, the number of CI runs, and whether configuration files for coding agents exist. We keep only the repository name, the type of owner, counts and the size category, and the reason a candidate was not selected. We do not keep records of individual pull requests or their authors. These records are not published and are deleted at the same time as the raw data. Opt-out requests apply to the candidates as well.
- Run, job, pull request, and commit data, and the CI logs described below, are collected through the GitHub REST API. Requests are sent serially and kept within the rate limits. The only other things fetched from the repositories in this study are the configuration files and the temporary clone described below; the clone is fetched with git.
- For a limited number of failed jobs, the CI log is read to classify whether the failure came from the environment (for example, a network failure or a problem with the runner). The log text is not stored. Only the name of the category is kept.
- To find out how merges are controlled, we read the configuration of the repositories in this study (workflow definitions, branch protection and merge queue settings, CONTRIBUTING, and CODEOWNERS). The text of the files is not kept (except for the temporary copies for the runs in up to three repositories, described below). We keep whether each setting exists and its kind, a few setting values (such as whether a branch must be up to date before merging, the number of required checks, and which events start the workflows), whether CONTRIBUTING contains certain terms, and when the settings were changed.
- To set the thresholds for this inference, we read the branch protection settings of the candidates described above that were not selected for [targets.md](targets.md). For up to 60 of them, we also read the merge queue settings and a small number of recent merged pull requests (about 20 per repository). We keep only aggregate counts and a list of ratios that does not show which repository each one came from. The per-repository working records are deleted once the thresholds are set. Opt-out requests apply to these repositories as well.
- For some pairs of merged pull requests, the commits are temporarily cloned to check whether the two changes merge without a textual conflict. No code from the repository is run for this check. Only the result is kept (they merge, they conflict, or it could not be determined, with the kind of reason), and the clone is deleted afterwards.
- We use temporary clones in the same way to check whether merged pull requests changed the same files, directories, or packages. For this, we also read package definition files (such as `package.json`). No code is run for this check either. Only whether the changes overlap and the number of definition files are kept.
- To choose the repositories described in the next item (up to three), we temporarily clone some of the repositories in this study and use our own program to check the license, the CI configuration of the failed jobs, and whether dependency lock files exist. No code is run for this check either. Only the kinds of reasons why a repository did not qualify, and their counts, are kept. The clones are deleted after the check or once the measurement is finished.
- For up to three repositories, we run the tests or builds of failed CI jobs in isolated containers on our own machine, to check whether changes that were merged concurrently really interfered with each other.
  - We do this only where the license of the repository does not prevent it.
  - No credentials are given to the containers. The network is turned off while the tests run. It is used only to download dependencies.
  - Only whether the run passed or failed, its duration, and hashes of identifiers such as the names of failed tests are kept. The clone is deleted once the measurement is finished.
  - To set up the environment, we have an AI assistant (Claude, by Anthropic) read the CI configuration, the dependency definitions, and the settings that start the tests. Comments, author and contact fields, and email addresses are removed first. It does not read source code, commit history, or pull requests. We do not allow this content to be used to train AI models. Our copies of these files are deleted once the measurement is finished. The provider of the assistant keeps them as part of the conversation for a limited period under its terms (normally 30 days).

## Repositories in this study

The repositories are selected before collection starts and listed in [targets.md](targets.md) in this repository.

- For repositories owned by organizations, the name and the collection period are listed.
- Repositories owned by individuals are shown only as a count, because their names easily identify the owner. To ask whether your repository is included, contact us through the [GitHub profile](https://github.com/Surpris). We answer privately after confirming that you own it.
- We do not notify each repository individually, for example by opening an Issue.

## What is not stored

- Account names, personal names, and email addresses are replaced by a keyed hash (HMAC) when the data is collected. The original values are not stored. The key is kept outside the data and is destroyed when the raw data is deleted.
- Free text, such as pull request bodies and commit messages, is read only to extract traces of coding agents and numeric features. The text is discarded right after that and is not stored.
- The text of CI logs and the cloned commits are not stored (see "What is collected").
- Accounts that are bots or coding agents are kept under their own names, because the results are broken down by agent.

## Outputs

- Results are published as aggregates that do not identify individuals or individual pull requests, as open access.
- The collected data is not provided to third parties. The AI assistant is given only the configuration files described in "What is collected" and aggregates that do not identify individuals or individual pull requests.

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

Public identifiers of excluded activity (commit SHAs and pull request numbers) may remain in our private raw data as references from records we keep, for example when an excluded commit is the parent of someone else's commit. We do not keep the author, time, or content of the excluded activity.

To keep excluding records in later collection, we keep the list of excluded targets in a private place, even after the raw data is deleted. The list holds only repository names, account and organization names, and hash values of git identities, and no record of activity. The original values of git identities are not recorded.

### How to request

- Fill in the [opt-out request form](https://github.com/Surpris/evidence-ci-notice/issues/new?template=opt-out.yml). Issues in this repository are public.
- If you prefer to ask privately, contact us through the [GitHub profile](https://github.com/Surpris). A request about a git identity that is not linked to a GitHub account must be made this way.

### Verification

Filing the request from the account concerned is normally enough. If something is unclear, we may ask a follow-up question. We do not ask for your name, email address, or any other proof of identity.
