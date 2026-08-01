# K8sReady Comments

This repository is used exclusively to store and manage comments for articles published on [K8sReady.com](https://www.k8sready.com).

Comments are powered by [Giscus](https://giscus.app) and stored as GitHub Discussions in this repository.

## Purpose

This repository exists only for:

* Comments on K8sReady articles
* Replies to existing comments
* Reactions to comments
* Comment moderation
* Giscus configuration documentation

The source code for the website is maintained separately in:

[github.com/pierinho13/pierinho13.github.io](https://github.com/pierinho13/pierinho13.github.io)

## How it works

K8sReady is a static website built with Jekyll and hosted through GitHub Pages.

Because a static website does not have its own application server or database, comments are provided through Giscus.

Giscus connects each K8sReady article to a GitHub Discussion stored in this repository.

The flow is:

```text
K8sReady article
        |
        v
Giscus component embedded in the post layout
        |
        v
GitHub Discussion in this repository
        |
        v
Comments, replies and reactions displayed on the article
```

Each article is associated with a Discussion using its URL path.

For example:

```text
https://www.k8sready.com/2026/07/31/github-platform-operator/
```

is mapped using:

```text
/2026/07/31/github-platform-operator/
```

Giscus uses that path to locate or create the corresponding GitHub Discussion.

## Current Giscus configuration

The website currently uses the following Giscus configuration:

```html
<script src="https://giscus.app/client.js"
        data-repo="pierinho13/k8sready-comments"
        data-repo-id="R_kgDOTqKP4g"
        data-category="General"
        data-category-id="DIC_kwDOTqKP4s4DCczr"
        data-mapping="pathname"
        data-strict="0"
        data-reactions-enabled="1"
        data-emit-metadata="0"
        data-input-position="bottom"
        data-theme="preferred_color_scheme"
        data-lang="{% if page.lang == 'es' %}es{% else %}en{% endif %}"
        crossorigin="anonymous"
        async>
</script>
```

### Configuration details

| Setting                               | Purpose                                                   |
| ------------------------------------- | --------------------------------------------------------- |
| `data-repo`                           | Repository where GitHub Discussions are stored            |
| `data-repo-id`                        | Internal GitHub identifier for this repository            |
| `data-category`                       | Discussion category used for article comments             |
| `data-category-id`                    | Internal GitHub identifier for the Discussion category    |
| `data-mapping="pathname"`             | Maps each article to a Discussion using its URL path      |
| `data-strict="0"`                     | Allows Giscus to find an existing matching Discussion     |
| `data-reactions-enabled="1"`          | Enables GitHub reactions                                  |
| `data-emit-metadata="0"`              | Prevents Discussion metadata events from being emitted    |
| `data-input-position="bottom"`        | Places the comment form below existing comments           |
| `data-theme="preferred_color_scheme"` | Uses the visitor's preferred light or dark theme          |
| `data-lang`                           | Uses Spanish or English depending on the article language |

## Website integration

The Giscus script is included in:

```text
_layouts/post.html
```

This is the Jekyll layout used by all blog posts.

The website configuration applies the `post` layout to all files inside `_posts`, so comments appear automatically on all existing and future articles.

Relevant Jekyll configuration:

```yaml
defaults:
  - scope:
      path: "_posts"
      type: "posts"
    values:
      layout: "post"
```

This means that a new article only needs to be added to `_posts`.

No additional Giscus configuration is required for each new post.

For example:

```text
_posts/2026-08-01-example-article.md
```

will automatically include the comment section when Jekyll builds the website.

## Language handling

K8sReady contains articles in Spanish and English.

The Giscus interface language is selected through the `lang` value in the article front matter.

Spanish article:

```yaml
---
layout: post
title: "Título del artículo"
lang: es
---
```

English article:

```yaml
---
layout: post
title: "Article title"
lang: en
---
```

The layout uses:

```liquid
data-lang="{% if page.lang == 'es' %}es{% else %}en{% endif %}"
```

As a result:

* Spanish posts display the Giscus interface in Spanish.
* English posts display the Giscus interface in English.

## GitHub repository requirements

For Giscus to work, this repository must remain:

* Public
* Accessible by the Giscus GitHub App
* Configured with GitHub Discussions enabled

GitHub Discussions can be enabled from:

```text
Repository
  → Settings
  → General
  → Features
  → Discussions
```

The Giscus GitHub App must also have access to this repository.

If Giscus stops working, verify:

1. The repository is still public.
2. GitHub Discussions are enabled.
3. The `General` Discussion category still exists.
4. The Giscus GitHub App still has access.
5. The repository ID and category ID have not changed.
6. The script is still present in `_layouts/post.html`.

## Reconfiguring Giscus

To regenerate or update the configuration:

1. Open [giscus.app](https://giscus.app).
2. Enter:

```text
pierinho13/k8sready-comments
```

3. Confirm that the repository meets all Giscus requirements.
4. Select the Discussion mapping:

```text
Discussion title contains page pathname
```

5. Select the category:

```text
General
```

6. Enable reactions if desired.
7. Select the preferred comment input position.
8. Copy the generated script.
9. Update the script in:

```text
_layouts/post.html
```

When regenerating the configuration, verify that these values match the repository:

```text
data-repo-id="R_kgDOTqKP4g"
data-category-id="DIC_kwDOTqKP4s4DCczr"
```

## Authentication

Visitors can read comments without signing in.

To publish a comment, reply, or reaction, visitors must sign in with a GitHub account and authorize Giscus.

Anonymous comments are not supported because all comments and reactions are stored as GitHub Discussion activity.

This authentication requirement also helps reduce automated spam.

## Discussion creation

A Discussion does not need to be manually created for every article.

When the first comment is submitted on an article, Giscus creates the corresponding Discussion automatically.

The Discussion is then reused for future comments, replies, and reactions on that article.

Because the mapping uses `pathname`, changing an article URL may cause Giscus to treat it as a different article.

For this reason, published article URLs should remain stable.

## Comment moderation

Comments can be managed directly from the Discussions section of this repository.

Repository maintainers can:

* Edit Discussions
* Delete comments
* Hide comments
* Lock Discussions
* Report abusive content
* Block disruptive users

Comments should be:

* Relevant to the article
* Respectful and constructive
* Free from spam or promotional content
* Appropriate for a technical and professional community

Comments that violate these guidelines may be edited, hidden, or removed.

## Issues and pull requests

Issues and pull requests are not used in this repository.

For questions, bugs, or contributions related to the K8sReady website, use the main website repository:

[github.com/pierinho13/pierinho13.github.io](https://github.com/pierinho13/pierinho13.github.io)

For discussions about a specific article, comment directly on that article at:

[K8sReady.com](https://www.k8sready.com)

## Maintenance notes

When changing the website domain, article permalink structure, repository name, or Discussion category, review the Giscus configuration.

Changes that may affect the integration include:

* Renaming this repository
* Moving the repository to another GitHub account or organization
* Replacing the `General` Discussion category
* Changing article URLs
* Changing Jekyll permalink settings
* Removing the Giscus GitHub App
* Making the repository private
* Disabling GitHub Discussions

The current article mapping depends on:

```html
data-mapping="pathname"
```

The current Jekyll permalink configuration is:

```yaml
permalink: pretty
```

Keeping both configurations stable ensures that existing articles continue using their original Discussions.

---

K8sReady covers Kubernetes, Platform Engineering, Cloud Native technologies, and open-source infrastructure tooling.
