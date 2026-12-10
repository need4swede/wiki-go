---
order: 10
---

# Spotlight

An artwork header showing content to watch next.
Spotlight picks from your library using watch progress, release dates, and recent activity.
It appears on Home, Movies, and Shows, plus Music on Apple TV.

## What Each Item Shows

- The show or movie logo, with a text title when no logo is available
- A headline saying why the item is featured and when, such as **Season 17 arrived yesterday**
- Optional details, such as the season and episode, length, end time, and rating
- An **Open** button, where one is turned on (see [Spotlight Header](#spotlight-header))

An item you have started shows the time left in its headline, with a progress bar beside it on Apple TV.
Open the item's page to read its synopsis.

## Spotlight Categories

Each item is featured for one of these reasons, and its headline follows it:

| Reason | Criteria |
|--------|----------|
| **Continue** | Movies or episodes you've started but haven't finished, plus Next Up items used to fill a short rotation |
| **New Episode** | A recent episode from a continuing show you're caught up with, aired within the last week |
| **New Season** | A season that premiered within the last two weeks in a show you've watched before |
| **New Series** | A show that premiered within the last two weeks |
| **New Release** | A recent movie release, using its home-release date when TMDB enrichment is available |
| **Featured Rows** | Titles from [Custom Sections](/browsing/home-screen/custom-sections) with **Feature in Spotlight** enabled |
| **Recently Added** | Recent library additions used to fill a short rotation |

## How Items Are Ranked

With **Automatic** priority, Neptune weighs each candidate by its release date, your watch progress, and recent activity.
New episodes and seasons of shows you watch get strong priority, followed by new movies and shows, unfinished items, and recent additions.
The final order depends on how those factors combine.

A few refinements keep the queue sensible:

- One show takes one slot, even when several episodes or reasons qualify.
- New Episode highlights focus on continuing shows and the season you're caught up with.
- A season you're already working through gives way to its next episode.
- With TMDB enrichment, new movies use their **home release date**, when they reach streaming or digital. Without it, Neptune uses the server's premiere date.

When too few items qualify, Neptune fills the remaining slots from Next Up, recent movies, and Recently Added.
Your hidden content types stay hidden during this process too.
The Spotlight Limit is a maximum; a smaller library may have fewer eligible items.

## Navigation

### Apple TV

The whole header is one control.

| Action | Control |
|--------|---------|
| Open the item's page | Press Select |
| Open quick actions | Hold Select |
| Next item | Press Right, or swipe left on the touch surface |
| Previous item | Press Left, or swipe right on the touch surface |
| Browse the rows | Press Down |
| Return to the Spotlight | Press Up from the first row |

Items wrap around when you reach either end.
Select opens the item's page.
With [Impatient Mode](/settings/home#impatient-mode) on, Select plays the item instead.
If Impatient Mode is limited to Continue Watching and Next Up, only those items play at once.

Pressing Up quickly from the rows stops on the Spotlight.
Another Up opens Compass.

### iPhone and iPad

Swipe left or right across the artwork to change items.
Swiping past either end keeps going in the same direction, so the items loop.
Tap **Open** to open the item's page, or touch and hold for quick actions.
With Impatient Mode on, **Open** plays the item instead.

With Spotlight at the top of Home, a longer pull down on the artwork opens details when you release.
For an episode, this opens its show.
This always opens the page, even with Impatient Mode on.
When you go Back from an item you opened from the Spotlight, the page closes into the header it came from, and Home returns to the top.
Home refreshes automatically; pull-to-refresh returns when Spotlight isn't the header.

### Auto-Rotation

Spotlight rotates automatically, and manual paging starts a fresh interval.
The current item's position pill fills as its time runs.
Rotation pauses during playback and while Neptune is in the background.
On Apple TV, it also pauses while you browse the rows or open an item's page.

### Screensaver

On Apple TV, leave the Spotlight alone for four items and everything over the artwork fades away.
The artwork keeps rotating as a gallery.
Press Left or Right to page through items while in the screensaver, or press any other button to bring everything back.
That wake-up press does nothing else.

Turn this off with **Settings > Home > Spotlight > Spotlight Screensaver**.

## Spotlight Style

Choose how Spotlight sits on the page in **Settings > Home > Spotlight**:

On Apple TV, **Spotlight Style** offers three options:

| Style | Behavior |
|-------|----------|
| **Default** | Large header with the first row peeking beneath, and the page scrolls between Spotlight and the rows |
| **Fullscreen** | Spotlight fills the screen. Down fades into the rows; Up from the first row brings Spotlight back |
| **Windowed** | Always displays as an inline card, even in first place, on Home, Movies, Shows, and Music |

**Default** is the default for new accounts.
**Blur First Row** applies to **Default** (keeps the peeking row softly out of focus until you move down, on by default).
**Spotlight Screensaver** applies to **Default** and **Fullscreen**.
Only the options that apply to the active style appear beneath **Spotlight Style**.

On iPhone and iPad, **Windowed** is a switch under **Settings > Home > Spotlight** (off by default).
Turn it on to show Spotlight as an inline card even at the top of Home, Movies, and Shows, restoring pull-to-refresh on Home.

## Spotlight Header

**Settings > Home > Spotlight > Spotlight Header** chooses what shows over the artwork.
It works on Apple TV, iPhone, and iPad.

| Option | What it shows |
|--------|---------------|
| **Default** | The logo and the headline |
| **Customize** | Only the parts you pick |

Customize lets you turn each part on or off:

- **Logo**
- **Headline**
- **Details**, with **Season & Episode**, **Length**, **Ends**, and **Rating** as separate columns
- **Open** (Apple TV only)

The artwork always shows.
With everything off, you see only the picture.
Apple TV has no **Open** button by default.
Select still opens the item, and the header has no focus highlight.
iPhone and iPad always show **Open**, because it is their way into the item.

On Apple TV, Customize opens a full-screen preview, and **Save** keeps your changes.
On iPhone and iPad, each switch applies at once.
Opening an item from the Spotlight carries its logo onto the item's page, and Back carries it home again.

## Placement and Visibility

Spotlight becomes the page header when it's the first visible section.
Move it below another section in the Home editor and it becomes a card in that position instead.
Hide the section to remove it.

On Apple TV, the card is one focus target: Left/Right changes items, Select opens details, and holding Select opens quick actions.
On iPhone and iPad, swipe to browse and touch and hold for quick actions. Tapping follows your [Impatient Mode](/settings/home#impatient-mode) setting.

See [Customizing Sections](/browsing/home-screen#customizing-sections) for moving or hiding Spotlight.

## Spotlight Content

Open **Settings > Home > Spotlight > Spotlight Content** to choose what appears:

- **New Episodes**
- **New Seasons**
- **New Movies**
- **New Shows**
- **Continue Watching**
- **Featured Rows**
- **Recently Added**

At least one type stays enabled.
These choices apply to Home, Movies, and Shows. Music keeps its own music-video Spotlight.

| Priority | Behavior |
|----------|----------|
| **Automatic** | Neptune ranks items using release dates, watch progress, and recent activity |
| **Custom** | Types near the top lead the rotation and appear more often, while leaving room for the other enabled types |

On Apple TV, use **Move** to change a type's position in Custom priority, then **Done** to save.
Back asks whether to save or discard unsaved changes.
On iPhone and iPad, use the toggles and drag handles; changes save as you make them.

## Per-Tab Queues

Each content tab builds its own Spotlight:

| Tab | What's Included |
|-----|-----------------|
| **Home** | Movies, episodes, seasons, and shows from the enabled content types |
| **Movies** | Movies only |
| **Shows** | Episodes, seasons, and shows only |
| **Music** (Apple TV) | Music videos only |

## Settings

**Settings > Home > Spotlight** controls:

| Setting | Description |
|---------|-------------|
| **Spotlight Content** | Choose content types and Automatic or Custom priority |
| **Spotlight Limit** | Maximum items in the rotation, default 8. Apple TV offers 4, 6, 8, 10, or 12; iPhone and iPad offer 4, 8, or 12 |
| **Hide Watched** | Leave out movies and episodes you've watched and shows you've finished. Items in progress still appear as Continue Watching. Off by default |
| **Spotlight Header** | Default, or Customize which parts show over the artwork |
| **Spotlight Style** | Apple TV only. Choose **Default**, **Fullscreen**, or **Windowed** |
| **Windowed** | iPhone and iPad. Always show Spotlight as an inline card, even in first place. Off by default |
| **Blur First Row** | Apple TV only (Default style). Keep the peeking first row out of focus. On by default |
| **Spotlight Screensaver** | Apple TV only (Default and Fullscreen styles). Fade the details at idle and let the artwork keep rotating. On by default |

Spotlight choices follow your account when [Settings Sync](/plugins/mdm/settings-sync) is enabled.
