# Journey of a Gentleman

A Jekyll blog, published free by GitHub Pages.

## Write a post

In `_posts`, choose Add file > Create new file. Name it `2027-01-05-my-title.md` (date first, words joined by hyphens) and start it with:

    ---
    layout: post
    title: My Title
    category: journal
    ---
    Your words here.

Use `category: journal`, `category: notes` (Reading Notes) or `category: handwriting`.

## Add a photo

Upload it to `assets`, then put this in the post:

    ![Describe the picture](/assets/my-photo.jpg)

## Finish a book

In `_data/classics.yml`, move its title from `to_read` to `read`. The totals update themselves. The book shown on the front page is `on_loan` in `_config.yml`.
