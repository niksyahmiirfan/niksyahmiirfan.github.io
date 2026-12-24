# Posting to the blog

Every post is an entry in `posts.json`. Order doesn't matter: the page sorts newest first.

## A thought

Add one entry. Markdown works in `text`.

    [
      { "date": "2026-12-24", "text": "One missing space. Again." }
    ]

## An article

1. Add a Markdown file, such as `posts/my-first-article.md`. Don't repeat the title inside it.
2. Add an entry whose `slug` matches the file name. Use lowercase letters, numbers, and hyphens. `summary` is optional.

       { "date": "2026-12-24", "title": "My first article", "slug": "my-first-article", "summary": "One line for the list." }

Separate entries with commas. The site updates a minute or so after you commit.
