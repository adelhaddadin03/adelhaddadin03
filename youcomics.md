# Redrawing one page of a comic

[Try YouComics](https://youcomics.art) · [Back to my profile](https://github.com/adelhaddadin03)

I founded YouComics and built the web app from the database through the editor. Customers can choose a story, upload photos and make themselves the characters. The feature that best explains the backend is a small button in the editor that lets a reader redraw one page.

## What the reader can change

A caption with a typo and a drawing that needs another attempt are different problems. A reader can edit captions and speech bubbles on the free preview. After unlocking the book, they can also generate a new illustration for one page while keeping the other pages.

The editor gives a 20-page book a shared allowance of 40 redraws, with up to three per page. Two limits matter because the cost comes from generating new artwork. A book with 30 redraws remaining can still have a page that has used all three attempts.

| Reader action | Expected behavior |
| --- | --- |
| Edit the caption on a preview page | Keep the existing artwork |
| Request a redraw before unlocking | Explain how to unlock the book |
| Redraw a page that has reached its limit | Keep the current illustration and show the page limit |
| Use the last shared redraw | The remaining pages share the updated balance |

## Where the work sits

I built the editor with JavaScript and the API with Python and Flask. I wrote SQL migrations across more than 12 PostgreSQL tables on Supabase, including row-level security policies, partial unique indexes and JSONB data. I integrated Stripe for payments and the OpenAI, Anthropic and Gemini APIs for AI features.

Three questions guide how I think about a redraw request.

1. **Access.** Can this account edit this book? A visible button alone cannot establish permission.
2. **Concurrency.** If two browser tabs both see one redraw remaining, which request gets it? A useful test sends both requests together and checks the final balance.
3. **Recovery.** If an image provider times out, the reader still needs the previous illustration. A useful failure test checks the page, the remaining allowance and what happens on retry.

Those are design and test considerations. The commercial implementation and customer data stay private.

I also handle support. When a reader says “I can’t change this page,” the first thing I need to establish is whether they mean the text, the artwork or access to the rest of the book. That distinction matters just as much in the interface as it does in the API.
