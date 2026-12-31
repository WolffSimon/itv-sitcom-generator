# ITV Sitcom Generator

Title cards for British sitcoms of 1966 to 1989 that were never made.

The page carries one line under its heading: "Remember those 1970s ITV sitcoms? Probably not, and most of them are mercifully no longer shown." (his, 31 December 2026)

> **Oh Mr Pelmet, I Didn't Know You Were The Charwoman**
> Southern, 1983
>
> Mr Pelmet: Tom Courtenay · Mr Blenkinsop: Tony Booth
>
> Now available as a bootleg DVD at Crich Car Boot. *Contains language and attitudes of the time.*
>
> Earn your EdD in ninety minutes at Jeremy Thorpe\* University, Sunny Beach.
> \*Not the famous one

That is card `#p2k`. Every card is put together at random from a recursive grammar. The programmes and the universities are made up. The cast lists name real actors, and the sponsor lines name real politicians, places, chemical reactions and old British brands, purely as jokes. Gilmour & Waters LLP, Bulsara & May, Buckingham, Nicks and Partners, Amodei and Amodei, Huang and Co. and Altman & Sons Fine Menswear are invented firms. None of them sponsored anything here. This project has nothing to do with ITV.

## Running it

Play it at https://wolffsimon.github.io/itv-sitcom-generator/.

To run your own copy, open `index.html` in a browser. It needs no server or build step, only its four images in `assets/`: the television set, the knob and two wallpapers, one for light mode and one for dark. Matthew made them with Google Gemini. A fifth, `assets/preview.jpg`, is the picture that appears when a link to the site is shared; it is a 1970s studio sitting room, also made with Gemini, with the title set on a card. The screen is live text behind the set's cut-out, and the right-hand knob turns a notch each time the channel changes. The two typefaces come from Google Fonts; without a connection the page falls back to Cooper Black, Georgia or Arial.

To put it on the web with GitHub Pages, go to **Settings → Pages**, choose **Deploy from a branch**, and pick `main` and `/ (root)`. The site appears at `https://<your-user>.github.io/<repository>/`. The sharing tags in the page's head point at this repository's address, so change `og:url` and `og:image` for a copy elsewhere.

- **Other side** changes channel to a new card.
- **Back** returns to the card before.
- **Copy** copies the title, credit, cast, where to watch it and any sponsor.

Each card has a code, which the page keeps in its address as `#p...`, so a link brings back the same card.

## How a card is made

A title is "Oh {name}, I Didn't Know You Were {ending}", where the name is one of fifteen, from Mr Bastable to Ms Le Guin. The ending can be another whole title, which can contain another, and so on.

About three programmes in ten are instead *X and Chips*, after *Curry and Chips* (LWT, 1969): Laksa, Ackee, Brunost, Matzah, Kimchi or Jollof and Chips, and half as often Khachapuri, Ful Medames, Salat Olivier, Chimichurri, Mealie Pap or Laverbread and Chips. One can be the whole title, or the programme a title turns out to be ("Oh Mr Khrushchev, I Didn't Know You Were Ackee and Chips"). Its lead is one of the usual names, it can have a sequel like any other programme, and every card with one carries the content warning.

About two programmes in ten are *Carry On* films, which promise innuendo and deliver a field manual: *Carry On Utilising The Kukri To Dispatch Enemies With Speed And Efficiency*, *Carry On Toasting Each Guest In Turn At The Direction Of The Tamada*, *Carry On Ensuring Compliance With Part G Of The Building Regulations* and seventeen others. Half are someone's customs, accurate and utterly out of place; half are manuals. Like X and Chips, one can be the whole title or the programme a title turns out to be, with a lead from the usual names and a sequel like any other. Every card with one casts at least two of Sid James, Barbara Windsor, Charles Hawtrey and Bernard Bresslaw (on a Border or Grampian two-hander, one of them and Gudrun Ure).

| Part | Chance |
| --- | --- |
| The ending is another whole title (nesting) | 1 in 5, at every level |
| A nested title keeps its own region and year | about 1 in 3 |
| ": The Next Generation" | 14%, at every level |
| " 2000" or " 2050" | 3% each, at every level |
| ": Deep Space Nine" or " DSV" | 1 in 400 each, at every level |
| The ending is "The Rabbi" | 1 in 13 |
| The ending is "On The Council", "The Charwoman", "Still Here" or "The Shop Steward" | 1 in 17 each |
| The ending is "Carrying On" | about 1 in 18 |
| A second place to watch it | about 1 in 3 |
| A sponsor | every card |
| The whole title is *X and Chips* | 3 in 10 |
| A nested programme is *X and Chips* | 3 in 10, at every level |
| The whole title is a *Carry On* | 2 in 10 |
| A nested programme is a *Carry On* | 2 in 10, at every level |
| The ending is "Algonquin", "A Shaker", "Assyrian", "Scythian", "Okinawan" or "A Zoroastrian" | about 1 in 57 each |
| A content warning | about 1 in 3, and always with the "Foreign" and "Barbadian" endings and with *X and Chips* |

The cast is every character named in the title, plus one to three supporting characters, each played by an actor picked at random. Actors can play more than one part. Whenever a title ends in "Mr Pastry", Richard Hearne plays Mr Pastry. Whenever programmes are nested three deep or more, the card ends its cast with "Guest starring Mr Hofstadter as Mr Hofstadter". The company also includes Thora Hird, Jean Alexander, Tony Booth, Warren Mitchell, Rudolph Walker, Sid James, Barbara Windsor, Charles Hawtrey, Bernard Bresslaw and Don Warrington. Neither Rudolph Walker nor Don Warrington is ever cast as the character the title calls Barbadian. (On 31 December 2026 the "Black" ending became "Foreign" and "Afro-Caribbean" became "Barbadian".) When a card's region is Border or Grampian, one surname on the card gets a Mc, Gudrun Ure is in the cast, and half the time an Algonquin, Shaker, Assyrian, Scythian, Okinawan or Zoroastrian in the title turns out to be A Jacobite. Jacobites appear nowhere else.

Whenever a programme on the card is a 2000 or 2050 instalment, the cast includes a Robo-Charwoman, played by an actor picked at random like everyone else.

About one card in a hundred is not one of these at all: it is *Oh Mr Astable, I Didn't Know You Could Be Used As An Analogue To Digital Converter*, with Mr Astable in the cast.

About one card in four rolls its programme's end credits instead: a *You Have Been Watching* scroll, with the cast as actor and role, three gags from their own slots (Bond films to return in, costumes and who supplied them, where it was filmed "entirely on location", thanks, kind permissions, animals harmed or not, resemblances, theme tunes), next week's programme, the copyright in Roman numerals, and a sponsor of their own. Three rolls in four end on a disavowal: the county board of education that accredits the university sponsor, wishing to clarify that it has never heard of a university named after a disgraced public figure, in a town of the Blackwater Valley or the Reading and Basingstoke commuter belt, in a Midwestern state (Wokingham comes up twice as often, being the funniest); or one of the card sponsors taking something back (Bulsara & May did not act for the defendant in the matter of champerty; Patten, Henri and Partners withdraw their earlier statements on The Driller Killer, or on other lost media that turned out made up, crap or harmless; Birds Eye cannot guarantee it's chips; Mr Waters is still not a member of the partnership). The rest end on Amodei and Amodei or Huang and Co. It is the same programme the title card would have shown. Under reduced motion the credits sit still and can be scrolled by hand.

Every card has a sponsor. Out of a hundred cards:
- 16: the university: a qualification, doctorate or civic dignity, a preposterously short time, an also-ran (Michael Heseltine and Rosie Barnes among them) and a place you probably aren't going to check (Samtredia to Tiraspol), or Farnborough, Iowa. About 1 in 4 of these is accredited by a rural Kenyan county's Board of Education.
- 14: Bulsara & May, solicitors, with an archaic or peculiar offence ("Accused of handling salmon in suspicious circumstances? Call Bulsara & May NOW.")
- 12: Patten, Henri and Partners, with a moral panic ("Want the facts on Clackers? Click here for more.")
- 12: Learnera, with a named reaction of organic synthesis
- 12: period brands: Birds Eye Potato Waffles ("They're waffly versatile!"), Birds Eye Grillsteaks ("We hope it's chips!"), Cookeen ("Give us a little lift with Cookeen!") and Cadbury's Smash ("For mash get Smash!")
- 8: Innes and Stanshall, with an instrument ("Because Credit Default Swaps don't have to be taxing.")
- 8: Buckingham, Nicks and Partners, with an instrument ("Thinking of getting into Tontines? Talk to Buckingham, Nicks and Partners.")
- 8: McGough & Co, with a statute ("Tired of consequential losses arising from the Reservoirs Act 1975? Talk to McGough & Co.")
- 6: Gilmour & Waters LLP, who would like it to be known that Mr Waters is no longer a member of their partnership
- 4: Northex Defence Dynamics ("If you want peace, prepare for war.")

Patten, Henri and Partners and McGough & Co come from the Traybake generator. The shares were rearranged on 31 December 2026, which changed the sponsor on most older links.

## Adding jokes

Everything the generator can say is in the lists at the top of the script in `index.html`, under "The grammar". Add to a list and the new entry can turn up at once.

One thing to know: a card's code fixes a sequence of random numbers, not a choice. If a list gets longer, the same number can land on a different entry, so some old links will show something different. Two things avoid this. "The Rabbi", Mr Astable, *X and Chips* (from the bottom of the share), *Carry On* (the slice above it), "Carrying On" (below the newer endings), the Carry On four (below the newer actors), the end credits, Don Warrington, the newer actors, Border and Grampian, the doctorates, the newer candidates and Farnborough, Iowa each take a slice from the top of every existing entry's share, so only the cards that land in that slice change. (A card that lands on the Gilmour & Waters notice also gets a new warning and cast, because the notice uses fewer random numbers than the line it replaces.) The cast is drawn after everything else, so adding actors never changes a title.

## Licence

MIT. See `LICENSE`.
