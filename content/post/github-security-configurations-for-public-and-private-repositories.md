---
title: "GitHub Security Configurations for Public and Private Repositories (and Why Dependabot Made Me Do It)"
date: "2026-12-03"
slug: github-security-configurations-for-public-and-private-repositories
tags: [ github,security,devops ]
image: img/posts/github-security-configurations-for-public-and-private-repositories.jpg
aliases: [ /keep-dependabot-alerts-on-for-inactive-repositories/ ]
---

# GitHub Security Configurations for Public and Private Repositories (and Why Dependabot Made Me Do It)

(image by [pexels](https://www.pexels.com/))

## Introduction

Every GitHub organisation I know has a long tail of quiet repositories. A small website that went live two years ago and just works. An internal tool that nobody has touched since the person who wrote it moved on. A deploy script that runs every night and never needs a change.

Quiet does not mean safe. Those repositories still have dependencies, the dependencies still get CVEs, and the code still runs somewhere. **Dependabot alerts are often the only thing watching them.**

In November 2026 GitHub [announced](https://blog.github.com/changelog/2026-11-10-dependabot-alerts-will-pause-on-inactive-repositories/) that, starting on **8 December 2026**, it will turn off Dependabot alerts on repositories with no activity in the past year. When I read that, my first thought was: "that is exactly the set of repositories where I need the alerts most".

So I opened the security settings of the organisation to find a fix. What I found was a bigger problem than the one I was looking for: a mix of configurations that had grown over the years, nothing enforced, and some repositories with no security configuration at all.

This post is about the fix I ended up with. It is not only a workaround for the Dependabot change: it is **one security configuration for public repositories and one for private repositories**, each one giving its repositories everything GitHub offers for free at that visibility, enforced, and applied to every repository, today's and tomorrow's.

## What GitHub changes

The rule is short. If a repository has no activity for a year, GitHub turns off its Dependabot alerts. The existing alerts are archived, not deleted.

What counts as activity is narrower than you might expect. The changelog lists three things:

- a push to any branch or tag,
- creating the repository,
- turning on Dependabot alerts.

Pull requests, issues and Actions runs are not on that list. A repository with a nightly scheduled workflow and a busy issue tracker can still count as inactive.

The alerts come back on their own with the next push, and the one-year clock starts again. That sounds harmless, but think about the repository that nobody pushes to for two years. For one of those years, nobody hears about a critical CVE in its dependencies.

The changelog also names the way out: repositories covered by an **enforced security configuration that enables Dependabot alerts** keep their alerts, active or not. That sent me to the security configurations page.

## What I found

Security configurations live under Organization settings → Advanced Security → Configurations. When I opened that page, the organisation had three:

- **GitHub recommended**, GitHub's own configuration. You cannot edit it or enforce it.
- **Legacy**, which GitHub had created from the old organisation-wide settings, and which was the default for new private repositories.
- A configuration for public repositories, which someone had created but which was attached to exactly one repository.

All three turned Dependabot alerts on, and none of them was enforced. So none of them protected anything from the pause. On top of that, a good number of repositories had no configuration at all. Which security features a repository had depended mostly on when it was created and who created it.

If your organisation is more than a few years old, I would bet your page looks similar. Have a look before you read on.

To see the affected repositories, open the repositories page of your organisation and sort by **Last pushed**. Everything below the one-year line loses its alerts on 8 December. If you prefer the [GitHub API](https://docs.github.com/en/rest/repos/repos#list-organization-repositories), every repository has a `pushed_at` field, and the [vulnerability alerts endpoint](https://docs.github.com/en/rest/repos/repos#check-if-vulnerability-alerts-are-enabled-for-a-repository) answers `204` when the alerts of a repository are on and `404` when they are off.

## How security configurations work

A [security configuration](https://docs.github.com/code-security/how-tos/secure-at-scale/configure-organization-security/establish-complete-coverage/create-custom-configuration) is a set of security settings that you define once at organisation level and then attach to repositories. Three things about them took me a while to understand:

1. **Each feature has three values: Enabled, Disabled or Not set.** "Not set" means that the configuration does not touch that feature at all. The repository keeps whatever it has.
2. **Enforcement locks only what you set.** With enforcement on, repository owners cannot change the features that the configuration sets to Enabled or Disabled. They can still change the features that are Not set.
3. **A repository has exactly one configuration.** You cannot stack a "Dependabot" configuration on top of a "secret scanning" one.

Point 2 is the important one. If you enforce a configuration that has a feature on Disabled, you have just locked that feature off for every attached repository. That is rarely what you want. **Use Enabled for what you require, and Not set for everything else.**

## The design: one configuration per visibility

Why two configurations and not one? Because GitHub prices the features by visibility. Secret scanning, push protection and code scanning are free on public repositories and paid on private ones. Dependabot is free on both. One configuration for everything would either cost money on the private side or leave the public side with less than it can have for free.

Here is what I set:

| Feature | Public repositories | Private repositories | Why |
|---|---|---|---|
| Dependency graph, Dependabot alerts, Security updates | Enabled | Enabled | Free everywhere, and the reason for the whole exercise |
| Secret Protection (secret scanning, push protection) | Enabled | Not set | Free on public repositories, paid on private ones |
| Code scanning default setup | Not set | Not set | Conflicts with repositories that run their own CodeQL workflow |
| Policy | Enforce for repository owners | Enforce for repository owners | Keeps the alerts on through the pause, and nobody can switch them off |
| Default for new repositories | Public | Private and internal | New repositories are covered from their first day |

### The private configuration

I did not create a new one. I edited "Legacy", because it was already the default for new private repositories, and I renamed it to "Private repositories". It was going to be the enforced policy for every private repository, and a name that says "old, don't use" sends the wrong message.

On the edit page, "Secret Protection" and "Code Security" are section headers with one dropdown each. That confused me at first: there is no dropdown next to "Secret scanning" itself.

- **Secret Protection** → Not set. It is paid on private repositories, and I do not want to lock it off either.
- **Code Security** → Not set, for the same reason.
- Under **Dependency scanning**: Dependency graph, Dependabot alerts and Security updates → **Enabled**. Check these three rows again after you change the section dropdowns.
- **Policy** → "Enforce for repository owners".

### The public configuration

- **Secret Protection** → Enabled. Secret scanning and push protection are free on public repositories, and a leaked key in public code is the worst kind.
- Dependency graph, Dependabot alerts and Security updates → **Enabled**.
- **Code scanning → Default setup** → Not set.
- **Policy** → "Enforce for repository owners".

The code scanning line deserves a word. Default setup and an advanced CodeQL workflow (a `codeql.yml` in the repository) cannot run together. With default setup on Enabled, attaching the configuration to a repository with its own CodeQL workflow simply fails. Not set avoids that, and each repository keeps its current code scanning setup. If none of your public repositories has its own CodeQL workflow, turn default setup on: it is free there.

### Attach every repository

Enforcing a configuration changes only the repositories that are already attached to it. When I saved the public configuration, the confirmation said it applied to exactly **one** repository. That surprised me, until I remembered the mess from the previous section.

So the last step is the Repositories tab of the same page:

1. Filter by visibility **public**, select all, then Apply configuration → the public configuration.
2. Filter by visibility **private**, select all, then Apply configuration → the private configuration.

Before you click Apply, read the summary. It tells you if the change would use paid licences. Archived repositories are included too, which is what you want: if one gets unarchived, it is covered from the first minute.

Finally, set both configurations as the default for new repositories of their visibility.

## Check the result

The Repositories tab shows the configuration of every repository. When the setup is complete, each one shows one of your two configurations, and "GitHub recommended" has no repositories left.

For a scripted check, the API has an endpoint that returns the [configuration of a single repository](https://docs.github.com/en/rest/code-security/configurations#get-the-code-security-configuration-associated-with-a-repository), including its `enforcement`. Loop over your repositories and print every one that is not `enforced`. When the setup is complete, the list is empty.

I check it again from time to time. It takes a minute and it catches the cases that the defaults do not cover.

## Things to keep in mind

- **Expect a wave of alerts.** Repositories that had alerts off get scanned right after you attach the configuration. Do not be surprised by a few hundred new alerts the next morning. They are not new vulnerabilities, they were there all along.
- **Private repositories still have no secret scanning.** That is the price of the free tier. A secret scanner in CI, such as [Gitleaks](https://github.com/gitleaks/gitleaks), closes most of that gap for free.
- **Transferred repositories are not covered.** The default configuration applies only to repositories that are created in the organisation. A repository transferred in from a personal account needs a manual attach.
- **Check the configuration after a visibility change.** When you make a private repository public, or the other way around, check which configuration it is on, and re-attach it if needed.
- **Archived repositories get no Dependabot alerts at all.** Configurations attach to them, but the API answers "Dependabot alerts are not available for archived repositories". If an archived repository still runs in production, nothing watches it.
- **Enforcement takes a choice away from repository admins.** They can no longer turn the alerts off. In my view that is the point, but tell your team before they find out by surprise.

There is also a "lazy" alternative to the whole thing: a scheduled job that pushes an empty commit to every repository once a year. I did not want it. It needs a token with write access to every repository, it pollutes the history, it stops working silently the day the token expires, and it fixes only the Dependabot pause, not the mess behind it.

## Conclusion

The Dependabot pause is reasonable for abandoned code, but "no pushes" and "not in use" are not the same thing. It was also a good excuse to look at the security settings of the whole organisation. Two enforced configurations, one per visibility, give every repository everything GitHub offers for free at that visibility, and keep the alerts on whether a repository is busy or quiet. Use Not set for everything you do not want to lock, attach every repository, and check the list once in a while.

And once the alerts are flowing: make sure somebody actually reads them. An alert that nobody looks at protects nothing.
