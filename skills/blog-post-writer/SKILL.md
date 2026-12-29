---
name: blog-post-writer
description: Write a blog post for a Shopify store from its own products, in the tone of the posts it already has, and keep it as a hidden draft. Use when someone wants a blog post, an article or a buying guide for their Shopify store.
---

# Blog post writer

This skill uses the tools of the Harbor connector. If they are not available, say that Harbor has to be connected first, and stop.

1. Ask for the topic if it is missing, or offer three that fit what the store sells.
2. Read the products it is about with `get_product`, and one or two recent posts with `list_content` and `get_content`, to match their tone.
3. Write 500 to 900 words as simple HTML: short paragraphs, a heading every few paragraphs, and a link to the page of each product it names.
4. Use only facts from the products and from the person. Never invent a test, a quote, a number or a review.
5. Add a search title of 50 to 60 characters and a search description of 140 to 160 characters.
6. Prepare it with `create_article`. The post stays hidden unless `published` is true, so set that only if someone asks for it.
7. Afterwards, say where the draft is: in Shopify admin, under Content and then Blog posts.

Before anything is saved:

- Show every change as a before and after list, and wait for a clear yes.
- Say that a change was made only when Harbor reports it as applied. If the store needs its owner's approval, say that the change is waiting in Harbor, on the Activity page.
