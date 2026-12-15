# IS 211 Course Project: Blogging Application

This web application is a blogging platform built with Python, Flask, and SQLite. Visitors can browse published posts in reverse chronological order from the home page, open individual post pages, and filter posts by category. Authenticated users can sign in to manage entries from a central dashboard where they can create posts, edit existing posts, toggle published and draft status, and delete posts.

When running `python app.py`, Flask starts the local server and connects to `blog.db` using `sqlite3` with `Row` mapping for template access. Public views query only published entries (`is_published = 1`) ordered newest first, while `/login` and `/logout` manage session state and protect `/dashboard` and post management routes.

The database model consists of a `users` table (`id`, `username`, `password`) to support account sign ins and a `posts` table (`id`, `title`, `author`, `category`, `content`, `published_at`, `is_published`) to store entry metadata, publication timestamps, category labels, and publish state.
