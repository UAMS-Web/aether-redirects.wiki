Written against v0.5.2.

The Redirects add-on serves redirects for a Statamic install: a `redirects` global set answered when a page is not found, rules on redirect domains such as `uams.info`, an edge manifest built from those rules, and a Control Panel workflow in which staff request vanity URLs, short links, QR codes and tagged URLs and an approver releases them.

This wiki holds the long-form documentation. The [README](https://github.com/UAMS-Web/aether-redirects#readme) keeps the requirements, the installation and the notes for a site that used the old package name.

## Getting started

*   [Installation (README)](https://github.com/UAMS-Web/aether-redirects#installation): add the package to a Statamic install.
*   [Setting up a site](Setting-up-a-site): the collections, global sets and blueprints the host site creates, and the order to do it in.
*   [Your first vanity URL](Your-first-vanity-URL): request a vanity URL, approve it and see it serve.

## Guides

*   [Requesting a vanity URL](Requesting-a-vanity-URL): domains, back-halves, validity dates, collisions and QR codes.
*   [Making a short link](Making-a-short-link): a generated code on `go.uams.edu`.
*   [Requesting a tagged URL](Requesting-a-tagged-URL): a destination with campaign parameters, with or without a vanity URL.
*   [Reviewing redirect requests](Reviewing-redirect-requests): approving and rejecting.
*   [Setting up redirect domains](Setting-up-redirect-domains): the domain list and the rules served on a domain.
*   [Writing redirect rules](Writing-redirect-rules): rules in the `redirects` global set and on a domain.
*   [Publishing the edge manifest](Publishing-the-edge-manifest): the command a deploy runs.
*   [Setting up tagged URL lists](Setting-up-tagged-URL-lists): the lookup lists, the cascade and the parameters a tagged URL carries.

## Troubleshooting

*   [Troubleshooting](Troubleshooting): one entry per symptom, with its cause and fix.

## Reference

*   [Configuration](Configuration): every key of `config/aether-redirects.php`.
*   [Permissions](Permissions): who may request, approve and manage.
*   [Redirect rules](Redirect-rules): rule fields, matching order and the `find_redirect_rule` tag.
*   [Commands](Commands): the three Artisan commands.
*   [Control Panel routes](Control-Panel-routes): the screens, navigation items and endpoints.
*   [Blueprints and collections](Blueprints-and-collections): which blueprint the add-on serves and which the site copies.

## Project

*   [Project](Project): where the add-on is developed and how to report a problem.
