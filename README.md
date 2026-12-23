# ITV Sitcom Generator

Title cards for British sitcoms of 1966 to 1989 that were never made.

> **Oh Mr Khrushchev, I Didn't Know You Were In**
> Yorkshire, 1985
>
> Mr Khrushchev: Alfie Bass · Mr Blenkinsop: Richard Hearn
>
> Now available on Pluto. *Contains language and attitudes of the time.*
>
> Earn your statue in the market square in two evenings at Jeremy Thorpe\* University, Samarkand.
> \*Not the famous one

That is card `#pg7`. Every card is put together at random from a recursive grammar. The programmes, the sponsors and the universities are all made up. The cast lists name real actors, and the sponsor lines name real politicians, places and chemical reactions, purely as jokes. This project has nothing to do with ITV.

## Running it

Open `index.html` in a browser. It is a single file and needs no server or build step. The two typefaces come from Google Fonts; without a connection the page falls back to Cooper Black, Georgia or Arial.

To put it on the web with GitHub Pages, go to **Settings → Pages**, choose **Deploy from a branch**, and pick `main` and `/ (root)`. The site appears at `https://<your-user>.github.io/<repository>/`.

- **Other side** changes channel to a new card.
- **Back** returns to the card before.
- **Copy** copies the title, credit, cast, where to watch it and any sponsor.

Each card has a code, which the page keeps in its address as `#p...`, so a link brings back the same card.

## How a card is made

A title is "Oh {name}, I Didn't Know You Were {ending}". The ending can be another whole title, which can contain another, and so on.

| Part | Chance |
| --- | --- |
| The ending is another whole title (nesting) | 1 in 5, at every level |
| A nested title keeps its own region and year | about 1 in 3 |
| ": The Next Generation" | 14%, at every level |
| " 2000" or " 2050" | 3% each, at every level |
| ": Deep Space Nine" or " DSV" | 1 in 400 each, at every level |
| The ending is "The Rabbi" | 1 in 13 |
| A second place to watch it | about 1 in 3 |
| A sponsor | 1 in 3 |
| A content warning | about 1 in 3, and always with the "Black" and "Afro-Caribbean" endings |

The cast is every character named in the title, plus one to three supporting characters, each played by an actor picked at random. Actors can play more than one part. Whenever a title ends in "Mr Pastry", Richard Hearn plays Mr Pastry.

The sponsors are:
- Innes and Stanshall, with an instrument ("Because Credit Default Swaps don't have to be taxing.")
- Gorman Roberts, with an instrument ("Thinking of getting into Tontines? Talk to Gorman Roberts.")
- Northex Defence Dynamics
- the university: a qualification or civic dignity, a preposterously short time, a mid-century also-ran and a tier 2 city. About 1 in 4 of these is accredited by a rural Kenyan county's Board of Education.
- Learnera, with a named reaction of organic synthesis

## Adding jokes

Everything the generator can say is in the lists at the top of the script in `index.html`, under "The grammar". Add to a list and the new entry can turn up at once.

One thing to know: a card's code fixes a sequence of random numbers, not a choice. If a list gets longer, the same number can land on a different entry, so some old links will show something different. Two places avoid this. "The Rabbi" and the Learnera sponsor each take a slice from the top of every existing entry's share, so only the cards that land in that slice change. The cast is drawn after everything else, so adding actors never changes a title.

## Licence

MIT. See `LICENSE`.
