---
order: 140
---

# Custom Sections

Beyond the built-in rows, Neptune lets you build your own Home sections.
A Custom Section can be a filtered **Row**, a **Gallery** with tabs for each person, collection, genre, decade, or studio, or a **Manual Row** of titles you pick yourself.

## Creating a Section

Open **Edit Home Layout** from **Settings > Home > Sections > Edit Home Layout**, or by holding any card on Home and choosing **Edit Home Layout**.
On iPad you can also hold Home in the navigation pill, slide to **Options**, then choose **Edit Layout**.

Choose **Add Section**, or **Add Section Below** from a row's options menu to place the new section directly beneath it.
On Apple TV, the new row locks into place on Home while a panel at the bottom lets you browse categories and preview each choice live in the locked row.
On iPhone and iPad, the same categories open in a sheet or floating panel while the locked row previews above.

| Category | What It Offers |
|----------|----------------|
| **From Your Library** | Collection, Genre, Person, Decade, and Library ("Recently Added in Movies") |
| **Suggested** | Unwatched Movies, Random Picks, Top Rated, Unwatched Favorites, and Watch Again |
| **Galleries** | Ready-made galleries for Collections, People, Genres, Decades, and Studios |
| **Your Own** | Build a custom **Row** or **Gallery** from scratch, or start a **Manual Row** |
| **From Your Server** | Your server's own Home rows (when available) |

Adding a section starts by choosing its type: **Row** or **Gallery**.
A **Row** is one strip of titles.
A **Gallery** is a set of tabs (collections, people, genres, decades, or studios) beside their matching titles.
Each type has its own steps in the builder:

- **Row:** About, **Style** (Posters or Wide), Filters, Sort & Size, and Name & Spotlight.
- **Gallery:** Gallery tabs, Libraries & Media, Filters, Sort & Size, and Name & Spotlight.

You can also add a collection, genre, decade, or person directly to the end of Home without opening the editor from a collection's hold menu, a Library genre or decade page, or a person's page.
The same control removes it again (**Remove from Home**).

## Libraries and Media Types

Choose one or more libraries to pull from, or leave every library included.
Then pick which media types the section can contain: movies, series, seasons, episodes, or music videos.

## Filters

Refine the section with any combination of:

| Filter | What it does |
|--------|--------------|
| **Genres** | Match **All** of the selected genres, or **Any** of them |
| **Person** | Only titles featuring a chosen actor, director, or other person |
| **Collection** | Only items belonging to a chosen collection |
| **Studio** | Titles from any of the studios you enter |
| **Year** | A single decade, or a custom year range |
| **Minimum Rating** | Only titles at or above a chosen rating |
| **Added Recently** | Items added in the last 30 days or last year |
| **Released Recently** | Items released in the last 30 days or last year |
| **Watched** | Watched only, unwatched only, or either |
| **Favorite** | Favorites only, or either |

Only filters your signed-in server can run are offered.

## Style and Galleries

Under **Style**, a **Row** can display vertical **Posters** or **Wide** 16:9 cards (using the same Movie and Series Card Image settings as Continue Watching).

A **Gallery** holds up to 12 **Collections**, **People**, **Genres**, **Decades**, or **Studios**, each shown beside its wide cards.
On Apple TV, the active tab sits on a selector card at the start of the row (press Up and Down to switch, Select to open all its titles).
On iPhone and iPad, a strip of names above the row switches between them.
Only the visible tab loads at a time, and the gallery's filters, sort, and row size apply to every tab.

Pick tabs with **Choose**, or use **Fill Automatically** (for collections, genres, and decades) to let Neptune populate tabs from titles that match the gallery's filters.
Turn on **A Different One Each Day** to show one tab per day, cycling across your picks in sync across devices (**Today** on Home).

## Sort Order and Row Size

Sort by **Date Added**, **Release Date**, **Title**, **Community Rating**, or **Random**, ascending or descending where that applies.
A row built on a collection can also keep the **Collection Order**.
Row size is 10, 20, 30, 40, or 50 items.

Choosing **Random** gives the section a fresh selection each time you launch the app, and it draws again every hour while Home stays open.

## Manual Rows

A **Manual Row** holds up to 40 movies, shows, seasons, episodes, or collections in the exact order you choose.

- Start one from **Add Section > Your Own > Manual Row**, name it, and search your libraries to add titles.
- Add or remove titles from any item's hold menu with **Add to Row** or **New Row**.
- Reorder or remove titles directly inside **Edit Home Layout**: on Apple TV, pick up a title with Select and move it with Left/Right (or Up/Down to another Manual row); on iPhone and iPad, drag titles to reorder or move them across Manual rows, or tap the minus badge to remove them.

## Name, Seasonal Rows, and Spotlight

Leave the name blank and Neptune names the section for you.

Under **Shows on Home**, you can set a section as **Seasonal** so it only appears between two dates each year (for example, October 1 to October 31, or December 15 to January 5).
Outside those dates it stays off Home and appears in **Edit Home Layout** marked **Out of Season**.

Turn on **Feature in Spotlight** to let a row's movies and shows take turns in the Home [Spotlight](/browsing/home-screen/spotlight), badged **Featured**.
A featured row loads with Home even when it sits further down the page.

A section that fills its row size gets a trailing **See All** card.
Selecting it opens the full, filtered result set in a browse grid.
Under Random sorting, that grid keeps the same order as the row until the next hourly refresh.

## Home Loading and Refresh

Custom Sections keep their current titles on screen until new ones arrive.
They reload when you return to Home after two minutes, when your server reports a library change, on Plex's 90-second check once a row is two minutes old, and when you pull to refresh on iPhone and iPad.

If a collection behind a Custom Section is deleted on the server, the row leaves Home while keeping its entry in Settings.
On Jellyfin, Emby, and Plex, if a collection is deleted and recreated with the same name, the row follows the new collection the next time Home loads.

## Syncing

With the [Neptune Plugin Suite](/plugins) installed, Custom Sections are backed up and synced across your devices.
Create a section on your iPhone and it shows up in the same position the next time you open Neptune on Apple TV.

## For Server Administrators

Administrators can also build Custom Sections through Neptune's MDM suite and add them to [Server Defaults](/plugins/mdm/server-defaults), a reusable [Server Profile](/plugins/mdm/server-profiles), or an individual user's managed Home layout.
Existing library permissions are always respected, so a managed section never surfaces content a user doesn't have access to.

Building and assigning sections from the Jellyfin plugin dashboard is free for every administrator.
Using the same native section builder inside Neptune on Apple TV, iPhone, and iPad to create or edit sections for other users requires [Neptune Pro](/neptune-pro) and Jellyfin administrator authorization.
