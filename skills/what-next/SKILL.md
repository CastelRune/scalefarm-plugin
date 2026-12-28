---
name: what-next
description: Find out what to change next in a website, an app or a Shopify store that ScaleFarm looks after, have the change built, and see whether it worked. Use when the person asks about ScaleFarm, its recommendations, its reports or its results, or wants to know what to fix first in a product connected to ScaleFarm.
---

# What to change next, with ScaleFarm

ScaleFarm reads how a product is used, recommends changes with the evidence behind each one, builds the changes its owner chooses, and measures what they did. This skill uses the tools of the ScaleFarm connector, which comes with this plugin.

## If the ScaleFarm tools are not there

The connector is not connected yet. Say so, and tell the person how to connect it:

- In the Claude app: open the ScaleFarm plugin from the plugins page, and connect ScaleFarm under **Connectors**.
- In Claude Code: type `/mcp`, choose ScaleFarm, and sign in.

A ScaleFarm account can be created on the way. Until it is connected, nothing about the person's product is known: do not guess figures or recommendations.

## Where to begin

1. Call `list_projects` to see the person's products and what waits for them.
2. No project yet: say so, give the `connect_a_product` address, and offer `show_example`, which is an invented recommendation.
3. A project whose setup is not finished: give its next step and the address where it continues.
4. Otherwise, call `list_recommendations` for the project. The most promising comes first.

When the person asks what happened lately, `get_report` has the latest report in plain words.

`start_analysis` has ScaleFarm look at the data again now. It uses raindrops, ScaleFarm's credits: say so, and do it when the person asks.

## Presenting a recommendation

- Give the change, the finding behind it, and how certain it is. `get_recommendation` has the detail.
- "Measured" findings rest on a large enough sample. Present the others as leads to test, and promise no gain.
- Where a project says it holds demo data, say that its figures are invented.

## Having a change built

- `build_recommendation` has ScaleFarm write the change in the product's code or theme. Do it when the person asks for it, for the recommendation they chose.
- It uses raindrops, ScaleFarm's credits. `get_recommendation` says about how many, and how many are left: tell the person before starting.
- It takes a few minutes. `get_recommendation` tells when it is ready.
- It writes to the person's own product: a new branch and a draft pull request on GitHub, or a hidden copy of the theme on Shopify.
- `stop_build` cancels a build in progress, and drops what was being written.
- ScaleFarm measures the changes it builds. A change written another way is not tied to its recommendation, so its effect is not measured. Say so if the person hesitates between the two: the choice is theirs.

## Putting a change live

- This publishes to the product people use: the pull request is merged, or the new theme becomes the store's live theme.
- Most of the time, the person looks at the change and puts it live on its ScaleFarm page: give them that address.
- Where Autonomous farm is on, a change goes live without a review, once it is built and its checks pass. Tell the person before the build, and continue once they agree.
- `merge_change` puts a built change live from the conversation. It is only accepted where Autonomous farm is on. Use it when the person asks for that change to go live, never on your own initiative.

## Afterwards

- `get_results` compares each change that went live with what came before, about two weeks later. That is a comparison, not proof of a cause.
- When the person does not want a recommendation, `dismiss_recommendation` keeps their reason, so ScaleFarm avoids proposing the same thing.
