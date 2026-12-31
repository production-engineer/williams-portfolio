# AI setup for small business

One page about AI setup for small businesses, with prices, posts, and a contact form. The site is static HTML with no build step and no dependencies.

## Add a post

In `index.html`, paste this block directly under the `Ideas about AI` heading, newest first, and delete the `No posts yet.` line if it is still there:

```html
<article class="post">
<h3>Title</h3>
<time datetime="2026-12-30">December 30, 2026</time>
<p>First paragraph.</p>
</article>
```

## Connect the contact form

Set `FORM_ENDPOINT` near the bottom of `index.html` to the form service address, such as the one Formspree gives you. While the value is empty, the page tells visitors that their message was not sent.

## Preview

Open `index.html` in a browser.

## Other pages

`pass-the-story.html` is a writing game. The main page does not link to it.
