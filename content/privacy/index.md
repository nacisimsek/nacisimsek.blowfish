---
title: "Privacy"
date: 2026-12-12T09:00:00+00:00
draft: false
build:
  list: never # stays out of the RSS feed, sitemap, search and llms.txt; the footer link still works

showDate : false
showDateOnlyInArticle : false
showDateUpdated : false
showHeadingAnchors : false
showPagination : false
showReadingTime : false
showTableOfContents : false
showTaxonomies : false
showWordCount : false
showSummary : false
sharingLinks : false
showEdit: false
showViews: false
showLikes: false
showAuthor: false
showComments: false
showRelatedContent: false
layoutBackgroundHeaderSpace: false
---

Last updated: 12 December 2026

This is the personal blog of Naci Simsek. There are no ads, no Google Analytics or similar tracking, no newsletter and nothing for sale. The site sets no cookies, except a short one after posting a comment (see Comments below).

For any question about this page, or to use the rights listed below, {{< contact-email text="send me an email" subject="Privacy" >}}.

## Hosting

GitHub Pages hosts this site. When a page is opened, GitHub logs the visitor's IP address for security purposes ([GitHub Pages: data collection](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages#data-collection)). I have no access to these logs.

## View and like counters

Each post shows how often it was viewed and liked. The counters run on Google Firebase:

- When a page opens, the browser loads the Firebase code from Google (`www.gstatic.com`) and signs in to Firebase with a random anonymous ID. No name, email address or account is used.
- The view and like counts are read and updated in Google Cloud Firestore. Google receives the IP address with these requests.
- Firebase keeps the anonymous ID in the browser's storage. The site also stores a small flag per page in the browser, so one browser counts a view only once and remembers its like.

The counters only hold numbers per page. They do not tell me who viewed or liked a post. More about Firebase: [Privacy and Security in Firebase](https://firebase.google.com/support/privacy).

## Comments

Comments run on [Isso](https://isso-comments.de), an open source comment server that I run on my own computer. Visitors reach it through Tailscale Funnel, a relay service of Tailscale Inc. The relay passes on the encrypted connection: Tailscale sees the IP address but cannot read the content ([Tailscale privacy policy](https://tailscale.com/privacy-policy)).

- The comment box loads only when a reader scrolls down to it. Until then, the browser does not contact the comment server.
- A comment stores the name, the text and, if given, an email address and a website. The email address is never shown.
- Each new comment waits for my approval. Comments that are not approved are deleted after 30 days.
- The comment server stores the IP address with the last part removed (for example `203.0.113.0`), to slow down spam.
- After posting, the browser keeps a cookie for 15 minutes so the comment can be edited or deleted. The name, email address and website are kept in the browser's local storage to fill in the form next time.

To have a comment changed or removed, send me an email.

## Buy Me a Coffee button

A Buy Me a Coffee button is loaded from `buymeacoffee.com` on every page. Loading it sends the IP address to Buy Me a Coffee. After a click, their [privacy policy](https://www.buymeacoffee.com/privacy-policy) applies.

## YouTube videos

One post embeds YouTube videos in privacy-enhanced mode (`youtube-nocookie.com`). Opening that post loads the player from YouTube, and Google receives the IP address. Playing a video is a direct use of YouTube, and [Google's privacy policy](https://policies.google.com/privacy) applies.

## Settings stored in the browser

The light or dark mode choice and the accessibility settings are kept in the browser's local storage. They never leave the browser.

## Share links

The share buttons under each post are plain links. Nothing is loaded from LinkedIn, X, Facebook or the other networks until one of them is clicked.

## Legal basis and rights

The data above is processed for a legitimate interest (Art. 6(1)(f) GDPR): to run the site safely, to show simple view and like counts, and to run the comment section.

Under the GDPR, every visitor may ask for access to their data, its correction or deletion, may object to the processing, and may complain to a data protection authority. As the counters hold no data that points to a person, a request about them can usually only be answered with "no data found".

## Changes

This page changes when the site starts or stops using a service. The date at the top shows the last change.
