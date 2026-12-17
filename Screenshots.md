# Screenshots

The phpBB Modders Wiki on a phpBB 3.3 board with prosilver. Click an image for the full size.

## Overview

[![Wiki overview page](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-overview.png)](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-overview.png)

## An article

[![Article view](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-article-view.png)](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-article-view.png)

## Editing

[![Edit form](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-edit.png)](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-edit.png)

## Pending review

Edits waiting for approval:

[![Pending articles awaiting approval](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-pending-articles.png)](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-pending-articles.png)

Comparing the live version with a pending edit shows, in the readable view, what the edit changes, with buttons to approve or reject it. **Source** shows the BBCode diff instead:

[![Readable compare of a pending edit, with approve and reject buttons](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-compare.png)](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-compare.png)

## Moderator controls

The version history page has a **Restore** link for each older version, and a **Moderator controls** menu for taking an article offline, moving it to a new name, or deleting it:

[![Version history with Restore links, and the moderator controls: set article inactive, move article, delete article](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-moderator-controls.png)](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-moderator-controls.png)

## Moving an article

**Move article** gives an article a new name. Every version, its uploaded files and its watchers move with it, and a redirect can be left at the old name:

[![The move form: new name, title, and leave a redirect at the old name](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-move.png)](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-move.png)

## Two people editing one article

With **Notice** (the default), the edit form names whoever else has the article open, and since when:

[![The edit form naming another editor](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-edit-notice.png)](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-edit-notice.png)

With **Lock**, a second editor is told who holds the article and until when; moderators also get **Break the lock**:

[![The page a second editor gets while the article is locked](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-edit-locked.png)](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-edit-locked.png)

The choice, and how long an editor holds an article, are under ACP > Extensions > Wiki > Settings:

[![The wiki settings in the ACP](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-acp-settings.png)](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-acp-settings.png)

## Protecting an article

**Protect article**, under Moderator controls, names the groups whose members may edit an article:

[![The Protect article page with a group ticked](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-protect.png)](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-protect.png)

A protected article says who may edit it, below the article; the padlock button among its buttons opens Protect article and turns red while the article is protected:

[![A protected article with its note](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-protected-article.png)](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-protected-article.png)

In the wiki's lists, a lock beside the title marks a protected article; hovering it names the groups:

[![Recent changes with a lock beside a protected article](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-protected-list.png)](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-protected-list.png)

## Templates

The templates page lists every template, with a **How to use templates** box, and under each template a preview and how to write it:

[![The templates page with its help box and a template's preview open](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-templates.png)](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-templates.png)

## Infobox, navbox and centred text

An article with an infobox floating at the right (a table with `class="infobox"`), a line in `<center>`, and a navbox: a `<details class="navbox">` box of links the reader can close. The starter templates `{{Infobox}}` and `{{Navbox}}` draw them:

[![An article with an infobox, a centred line and a navbox](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-infobox-navbox.png)](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-infobox-navbox.png)

## Starter templates

ACP > Extensions > Wiki > Starter templates gets the templates of [phpbbmodders/wiki-templates](https://github.com/phpbbmodders/wiki-templates) and installs the ones ticked. A template the board already has, and one whose page was edited on the board, are listed but not ticked:

[![The Starter templates page in the ACP](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-acp-starter-templates.png)](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-acp-starter-templates.png)

## BBCodes only for the wiki

ACP > Extensions > Wiki > BBCodes lists the board's custom BBCodes. A ticked one works only in wiki articles: posts, private messages and signatures can't use it, and its button shows only in the wiki editor:

[![The wiki BBCodes page in the ACP, with one BBCode ticked](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-acp-bbcodes.png)](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-acp-bbcodes.png)

## Categories

The categories page lists every category with its description, with a **How to use categories** box, and under each category its articles and how to add one:

[![The categories page with its help box and a category's articles open](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-categories.png)](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-categories.png)

## Linking between articles

Links written as `[[Article name]]`. Links to articles that don't exist yet are red. See [Linking between articles](Linking-between-articles).

[![An article with links to other articles](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-article-links.png)](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-article-links.png)

**What links here** below an article:

[![An article with its What links here list](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-what-links-here.png)](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-what-links-here.png)

The **Wiki link** button in the editor toolbar (outlined):

[![The Wiki link button in the editor toolbar](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-link-button.png)](https://raw.githubusercontent.com/phpbbmodders/phpbb-ext-wiki/main/docs/images/screenshots/wiki-link-button.png)
