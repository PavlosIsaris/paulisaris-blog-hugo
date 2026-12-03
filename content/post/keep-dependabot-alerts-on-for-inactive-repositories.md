---
title: "Keep Dependabot Alerts On for Inactive Repositories"
date: "2026-12-03"
tags: [ github,security,devops ]
image: img/posts/keep-dependabot-alerts-on-for-inactive-repositories.jpg
draft: true
---

# Keep Dependabot Alerts On for Inactive Repositories

(image by [pexels](https://www.pexels.com/))

## Introduction

Every GitHub organisation I know has a long tail of quiet repositories. A small website that went live two years ago and just works. An internal tool that nobody has touched since the person who wrote it moved on. A deploy script that runs every night and never needs a change.

Quiet does not mean safe. Those repositories still have dependencies, the dependencies still get CVEs, and the code still runs somewhere. **Dependabot alerts are often the only thing watching them.**

In November 2026 GitHub [announced](https://blog.github.com/changelog/2026-11-10-dependabot-alerts-will-pause-on-inactive-repositories/) that, starting on **8 December 2026**, it will turn off Dependabot alerts on repositories with no activity in the past year. When I read that, my first thought was: "that is exactly the set of repositories where I need the alerts most".

This post shows how I found the affected repositories and how I kept their alerts on, with a setting that also covers every repository that goes quiet in the future.

## What GitHub changes

The rule is short. If a repository has no activity for a year, GitHub turns off its Dependabot alerts. The existing alerts are archived, not deleted.

What counts as activity is narrower than you might expect. The changelog lists three things:

- a push to any branch or tag,
- creating the repository,
- turning on Dependabot alerts.

Pull requests, issues and Actions runs are not on that list. A repository with a nightly scheduled workflow and a busy issue tracker can still count as inactive.

The alerts come back on their own with the next push, and the one-year clock starts again. That sounds harmless, but think about the repository that nobody pushes to for two years. For one of those years, nobody hears about a critical CVE in its dependencies.

## Find the repositories that are affected

The last push date is a good first filter. Open the repositories page of your organisation and sort by **Last pushed**. Everything below the one-year line is a candidate. Skip the archived ones; I come back to them at the end.

If you prefer the [GitHub API](https://docs.github.com/en/rest/repos/repos#list-organization-repositories), every repository in the list has a `pushed_at` field. The API can also tell you whether Dependabot alerts are on for a repository: the [vulnerability alerts endpoint](https://docs.github.com/en/rest/repos/repos#check-if-vulnerability-alerts-are-enabled-for-a-repository) answers `204` when they are on and `404` when they are off.

In my case the list was short, but it was not the list I would have guessed. And it grows every month! A repository that had its last push in January joins it in January next year.

## Solution: an enforced security configuration

The changelog names the exemption: repositories covered by an **enforced security configuration that enables Dependabot alerts** keep their alerts, active or not.

A [security configuration](https://docs.github.com/code-security/how-tos/secure-at-scale/configure-organization-security/establish-complete-coverage/create-custom-configuration) is a set of security settings that you define once at organisation level and then attach to repositories. Three things about them took me a while to understand:

1. **Each feature has three values: Enabled, Disabled or Not set.** "Not set" means that the configuration does not touch that feature at all. The repository keeps whatever it has.
2. **Enforcement locks only what you set.** With enforcement on, repository owners cannot change the features that the configuration sets to Enabled or Disabled. They can still change the features that are Not set.
3. **A repository has exactly one configuration.** You cannot stack a "Dependabot" configuration on top of a "secret scanning" one.

Point 2 is the important one. If you enforce a configuration that has a feature on Disabled, you have just locked that feature off for every attached repository. That is rarely what you want.

You find them under Organization settings → Advanced Security → Configurations. When I opened that page, the organisation had three: GitHub's own "GitHub recommended", a "Legacy" one that GitHub had created from the old organisation settings, and one for public repositories. All three turned the alerts on, and none of them was enforced. So none of them protected anything from the pause.

The same information is available through the [code security configurations API](https://docs.github.com/en/rest/code-security/configurations): each configuration has a `dependabot_alerts` field and an `enforcement` field, which is `enforced` or `unenforced`.

## What I set up

I ended up with two configurations, one for public and one for private repositories. Two, because some features are free on public repositories and paid on private ones. One configuration for both would either cost money or leave the public repositories with less than they can have for free.

### The private configuration

On the edit page (Organization settings → Advanced Security → Configurations), "Secret Protection" and "Code Security" are now section headers with one dropdown each. That confused me at first: there is no dropdown next to "Secret scanning" itself.

- **Secret Protection** → Not set. It is paid on private repositories, and I do not want to lock it off either.
- **Code Security** → Not set, for the same reason.
- Under **Dependency scanning**: Dependency graph, Dependabot alerts and Security updates → **Enabled**. Check these three rows again after you change the section dropdowns.
- **Policy** → "Enforce for repository owners".

I also renamed the old "Legacy" configuration. It was going to be the active, enforced policy for every private repository, and a name that says "old, don't use" sends the wrong message.

### The public configuration

- **Secret Protection** → Enabled. Secret scanning and push protection are free on public repositories.
- Dependency graph, Dependabot alerts and Security updates → **Enabled**.
- **Code scanning → Default setup** → Not set.
- **Policy** → "Enforce for repository owners".

The code scanning line deserves a word. Default setup and an advanced CodeQL workflow (a `codeql.yml` in the repository) cannot run together. With default setup on Enabled, attaching the configuration to a repository with its own CodeQL workflow simply fails. Not set avoids that, and each repository keeps its current code scanning setup.

### Attach every repository

Enforcing a configuration changes only the repositories that are already attached to it. When I saved the public configuration, the confirmation said it applied to exactly **one** repository. The other public repositories were on GitHub's own "GitHub recommended" configuration, which you cannot enforce, or on no configuration at all.

So the last step is the Repositories tab of the same page:

1. Filter by visibility **public**, select all, then Apply configuration → the public configuration.
2. Filter by visibility **private**, select all, then Apply configuration → the private configuration.

Before you click Apply, read the summary. It tells you if the change would use paid licences.

Finally, set both configurations as the default for new repositories of their visibility, so a new repository is covered from its first day.

## Check the result

The Repositories tab shows the configuration of every repository. When the setup is complete, each one shows one of your two configurations, and "GitHub recommended" has no repositories left.

For a scripted check, the API has an endpoint that returns the [configuration of a single repository](https://docs.github.com/en/rest/code-security/configurations#get-the-code-security-configuration-associated-with-a-repository), including its `enforcement`. Loop over your repositories and print every one that is not `enforced`. When the setup is complete, the list is empty.

I check it again from time to time. It takes a minute and it catches the cases that the defaults do not cover.

## Things to keep in mind

- **Expect a wave of alerts.** Repositories that had alerts off get scanned right after you attach the configuration. Do not be surprised by a few hundred new alerts the next morning. They are not new vulnerabilities, they were there all along.
- **Transferred repositories are not covered.** The default configuration applies only to repositories that are created in the organisation. A repository transferred in from a personal account needs a manual attach.
- **Check the configuration after a visibility change.** When you make a private repository public, or the other way around, check which configuration it is on, and re-attach it if needed.
- **Archived repositories get no Dependabot alerts at all.** Configurations attach to them, but the API answers "Dependabot alerts are not available for archived repositories". If an archived repository still runs in production, nothing watches it.
- **Enforcement takes a choice away from repository admins.** They can no longer turn the alerts off. In my view that is the point, but tell your team before they find out by surprise.

There is also a "lazy" alternative: a scheduled job that pushes an empty commit to every repository once a year. I did not want it. It needs a token with write access to every repository, it pollutes the history, and it stops working silently the day the token expires.

## Conclusion

The pause is reasonable for abandoned code, but "no pushes" and "not in use" are not the same thing. An enforced security configuration with Dependabot alerts on is the supported way to keep the alerts, and it also covers every repository that goes quiet next month or next year. Use Not set for everything you do not want to lock, attach every repository, and check the list once in a while.

And once the alerts are flowing: make sure somebody actually reads them. An alert that nobody looks at protects nothing.
