# The night shift

An ASCII Christmas card you can play. Dot, the smallest elf at the North Pole, has one night, two foxes and one shell command: `trap`.

## Personal links

Put a name on the end of the URL. Use hyphens for spaces.

| Link | Greeting |
|---|---|
| `/Oscar` | Merry Christmas, Oscar! |
| `/Mary-Ann` | Merry Christmas, Mary Ann! |
| `/Sam-and-Joe` | Merry Christmas, Sam and Joe! |
| `/` | Merry Christmas! |

## Changing it

Everything is in `index.html`, with no build step. The line under the greeting is `MESSAGE`, near the top of the script.

If the site moves to a different address, update `og:image` in `index.html` so the WhatsApp preview still loads. `vercel.json` sends every name to the same page.
