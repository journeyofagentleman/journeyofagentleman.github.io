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

The category decides where the post appears:

| Category | Page |
|---|---|
| `journal` | Journal |
| `notes` | Reading Notes |
| `informed` | Well Informed |
| `etiquette` | Etiquette |
| `handwriting` | Handwriting |
| `letters` | Letter Writing |
| `thanks` | Thank-You Cards |

## Change the menu

`_data/menu.yml` runs every menu. Rename, reorder or add a line there and the whole site follows.

## Open a hidden page

Well Spoken, Well Dressed and their sections are ready but hidden. Open the file, such as `well-spoken.md`, write the page, and take out the line `published: false`. It then appears in the menus.

## Add a practice sheet

Upload the PDF to `assets`, then add a line for it in `_data/sheets.yml`.

## Add a photo

Upload it to `assets`, then put this in the post:

    ![Describe the picture](/assets/my-photo.jpg)

## Finish a book

In `_data/classics.yml`, move its title from `to_read` to `read`. The totals update themselves. The book shown on the front page is `on_loan` in `_config.yml`.
