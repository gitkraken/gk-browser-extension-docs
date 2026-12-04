---
title: GitKraken Browser Extension
description: "Install the GitKraken Browser Extension in Chrome, Firefox, or Edge to track pull requests in Launchpad and open repositories in GitKraken Desktop or GitLens."
post_date: "2023-10-04 23:17:28"
post_excerpt: "Install the GitKraken Browser Extension in Chrome, Firefox, or Edge to track pull requests in Launchpad and open repositories in GitKraken Desktop or GitLens."
product: GitKraken Browser Extension
feature: Browser Extension
content_type: home
audience: all
plan_required: [all]
os_support: [Chrome, Firefox, Edge]
git_hosts: [github, gitlab, bitbucket, azure-devops]
integrations: [github, gitlab, bitbucket, azure-devops]
status: GA
last_verified: 2025-06
llms_include: true
tags: [browser-extension, chrome, firefox, edge, launchpad, code-suggest, pull-requests]
taxonomy:
    category: browser-extension
custom_fields:
    nav_category: "browser-extension-home"
    nav_label: "GitKraken Browser Extension"
    nav_order: 10
    nav_parent: ""
    page_type: "main-index"
    rank_math_description: "Install the GitKraken Browser Extension in Chrome, Firefox, or Edge to track pull requests in Launchpad and open repositories in GitKraken Desktop or GitLens."
---

<kbd>Last updated: June 2025</kbd> 

The **GitKraken Browser Extension** connects your Git repositories on GitHub, GitLab, Bitbucket, or Azure DevOps with GitKraken. It helps you track and manage pull requests with a unified view in Launchpad.

***

## Requirements

* Google Chrome, Mozilla Firefox, or Microsoft Edge
* [GitKraken Desktop](https://www.gitkraken.com/git-client/try-free) or [GitLens](https://www.gitkraken.com/gitlens/try-free) for Visual Studio Code

***

## How to add the extension

To install the GitKraken Browser Extension:

1. Go to your browser's extension store:
   * <a href="https://chrome.google.com/webstore/detail/gitkraken/egmopflbpgdjmmkeabegohajillnebco">Add GitKraken to Chrome</a>
   * <a href="https://addons.mozilla.org/en-US/firefox/addon/gitkraken-browser-extension/">Add GitKraken to Firefox</a>
   * <a href="https://microsoftedge.microsoft.com/addons/detail/gitkraken/eehliiniplilmbgcnghhaneefihofjnl">Add GitKraken to Edge</a>
2. Select <kbd>Add to [Browser]</kbd> or <kbd>Get</kbd>.

> **Note:** For Firefox, you must manually allow permissions for each Git service. Select the extension icon while on the service’s site, click the gear icon, then choose <kbd>Always Allow on {service}</kbd>.

<figure>
    <img src='/wp-content/uploads/be-firefox-allow.png' class='img-bordered help-center-img center'>
    <figcaption style="color: #888; text-align: center;">Allowing service permissions in Firefox</figcaption>
</figure>

***

## Features

### Code Suggest

Code Suggest allows you to suggest and edit code across the entire project, not only the changed lines, when reviewing pull requests in GitLens, GitKraken Desktop, or GitKraken.dev.

You can:
- Suggest code changes in open pull requests.
- Review and accept suggestions in:
  - [GitKraken Desktop](/gitkraken-desktop/pull-requests/#how-to-accept-or-reject-suggestions)
  - [GitLens](/gitlens/gl-features-pull-requests-and-collaboration/#code-suggest)
  - [gitkraken.dev](/gk-dev/gk-dev-home/#code-suggest)

<figure>
    <img src="/wp-content/uploads/gkbe-code-suggest.png" class="img-bordered help-center-img center">
    <figcaption style="color: #888; text-align: center;">Suggest code edits across any part of the PR</figcaption>
</figure>

### Launchpad

The Launchpad dashboard groups pull requests by status: Ready to Merge, Needs My Review, Draft, and more.

You can:
- Open the pull request on the hosting service by selecting the PR number.
- Open the repo in GitKraken Desktop or GitLens by selecting the GitKraken logo.

<figure>
    <img src="/wp-content/uploads/gkbe-launchpad.png" class="img-bordered help-center-img center">
    <figcaption style="color: #888; text-align: center;">See pull requests grouped by workflow status</figcaption>
</figure>

### Open repositories, comparisons, and commits

**Open with GitKraken**: Use GitHub's and GitLab’s Clone dropdowns to open the repository in GitKraken Desktop or GitLens.

<figure>
    <img src="/wp-content/uploads/be-clone.png" class="img-bordered help-center-img center">
    <figcaption style="color: #888; text-align: center;">Open repositories directly in GitKraken or GitLens</figcaption>
</figure>

**Open Comparison in Visual Studio Code**: From a pull request view, select "Open Comparison in VS Code" for a seamless transition into GitLens.

<figure>
    <img src="/wp-content/uploads/be-pull-request.png" class="img-bordered help-center-img center">
    <figcaption style="color: #888; text-align: center;">Open PR comparisons directly in VS Code</figcaption>
</figure>

**Open with GitKraken on commit pages**: Adds a button on commit pages of supported Git services.

<figure>
    <img src="/wp-content/uploads/be-commit.png" class="img-bordered help-center-img center">
    <figcaption style="color: #888; text-align: center;">Quickly access commits using the extension</figcaption>
</figure>

### Opening in GitKraken Desktop

<figure>
    <img src='/wp-content/uploads/gkc-be-open-repo.gif' class='img-bordered help-center-img center'>
    <figcaption style="color: #888; text-align: center;">Open repositories directly in GitKraken Desktop</figcaption>
</figure>

### Opening in GitLens

<figure>
    <img src='/wp-content/uploads/gl-be-open-repo.gif' class='img-bordered help-center-img center'>
    <figcaption style="color: #888; text-align: center;">Open repositories directly in GitLens</figcaption>
</figure>


