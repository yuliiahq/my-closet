# My closet

Your wardrobe as an app. Photograph your clothes once, and get three outfits a day from what you already own, picked for the weather and your plans.

It is one HTML file that runs as a private [Claude artifact](https://claude.ai). There is no server to set up, and your clothes are saved in your own Claude account.

![The Today page with the weather, using example clothes](screenshot.jpg)

## What it does

- **Three outfits a day** for the weather, with rain by the hour and, if you allow it, today's plans from Google Calendar.
- **Remix.** Like the skirt but not the top? Tap the top and try the others that go with it.
- **Make your own outfit.** Tap + on a few pieces, see them together, then save the outfit or say no to it.
- **Outfit rules** for women's and men's clothes: colours, prints, fabrics, fit and occasions, down to belt and shoes. It learns from what you change.
- **Trips** with a packing list, and outfits only from what you packed.
- **Plan your week.** One tap fills seven days for each day's weather, without wearing the same top twice.
- **New buys from a screenshot.** A picture of the shop page or the order email fills in name, brand and price.
- **Your closet in numbers:** what you paid, cost per wear, near-duplicates, and the basics that would go with most of your clothes.
- **Keep or sell.** See what you haven't worn and what goes with nothing, and get a listing to paste into Vinted.
- **Wishlist** that checks a new piece against your closet before you buy it. Paste a shop link or add a screenshot of an ad or post, and get searches to find it for less.
- **Closets for other people.** Tap the name at the top to add one, each with its own clothes, rules and sizes.
- **Period calendar** (optional) for darker, comfier outfits on those days.
- **Five colour themes**: purple, navy, forest, graphite and clay.

## Set it up

You need a Claude account that can publish artifacts, and Claude Code (in the desktop app or the terminal).

1. Download or clone this repository and open its folder in Claude Code.
2. Paste this:

   > Publish index.html from this folder as a new private artifact called "My closet", with the capabilities in capabilities.json. Then give me the link.

3. Open the link and allow what it asks for. A short guide asks for your name, your city, your gender (female, male or prefer not to say) and what you like to wear. Gender only chooses the outfit rules, categories and sizes, and how Claude refers to you. You can try it with example clothes before you photograph your own.

### Deal finder (optional)

A second small page that compares prices: give it a screenshot, a link or a few words, and it searches shops and second-hand offers. It is separate because web search isn't available to a page that can use your Mac.

Publish `deal-finder/index.html` as its own private artifact, with the capabilities in `deal-finder/capabilities.json`. Then put its link into `deals:''` near the top of the main `index.html` and publish that again. Wishes then get a **Compare prices** button.

### On your phone

On an iPhone, open the link in Safari, tap **Share**, then **Add to Home Screen**.

### On a Mac

From the Claude desktop app you can install it as a Mac app. Only the Mac app can fetch live weather and cut the background out of your photos (it uses Apple Vision, so the Xcode command line tools must be installed). It asks for full access to do both. Everywhere else, you set the weather with one tap or use the last forecast from your Mac.

## Good photos

One piece per photo, in daylight, on a plain background. Three tops, two bottoms and a pair of shoes are enough to start.

## Privacy

- Your clothes, photos and notes are stored with your artifact. The rules in `capabilities.json` let only you read them.
- Claude sees your photos when it tags them, and your list of clothes, style notes and today's plans when it styles you.
- Lingerie stays blurred and is never sent to Claude for outfits. On period days Claude gets the clothing rules, not the reason.
- Calendar events are read when you open the app and are not saved. You can leave calendars out under **My style**.

## Limits

- It has been used mostly by one person, with one closet. Expect rough edges.
- The men's rules are newer and were tested on a made-up closet, not yet by a real person.
- Every closet in your copy is visible to you. If someone wants theirs private, they need their own copy.
- Posts on Instagram, TikTok and similar can't be opened from the app; use a screenshot. Many shops don't let apps read their pages either.
- Prices in the deal finder come from web search results, not from the shops themselves, so check them before you buy.
- Vinted has no way for private sellers to post from another app, so you paste the listing yourself.

## Licence

[MIT](LICENSE). The first version of the outfit picking was based on [Sardrobe](https://github.com/omarkawach/sardrobe) by Omar Kawach. This project isn't affiliated with Anthropic or Vinted.
