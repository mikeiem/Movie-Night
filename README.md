# Movie Night

**Stop scrolling, start watching.** Movie Night helps two people pick a movie they'll both enjoy, from the streaming services they already have.

**▶ Live app: https://mikeiem.github.io/Movie-Night/**

It's one self-contained `index.html` file (HTML, CSS and JavaScript together), with nothing to install and no build step. It's made for the iPhone: open the link in Safari, tap **Share → Add to Home Screen**, and it works like an app. It runs on desktop browsers too.

## How it works

Use your phone to *find* the movie, then watch it on your TV.

1. **Each of you lists movies you've watched**: liked, disliked or just seen. Quick rate shows well-known movies to tap through fast.
2. **Choose who it's for:** *For him*, *For her*, or *Both of us*. In *Both* mode, movies that fit both of your tastes rank first.
3. **Flip through suggestions** that are streaming on your services right now. Tap **Next** (or swipe left) for the next one, and swipe right to go back. Each one shows the poster, year, runtime, rating, genres, plot, where it streams, and *why* it was picked (for example "because you both liked Inception").
4. Tap **We'll watch this**. It's saved as tonight's pick, and the app shows which service has it and how to find it on your TV.
5. **After the movie, rate it**: a 👍 or 👎 from each of you on the Pick screen. The ratings go into *Our movies* automatically and make the next picks better. Unrated picks wait on a "Rate what you watched" card.
6. **🔥 Popular** shows the 100 most popular movies right now: on all your services, on just one (tap Netflix, Prime Video and so on), or on every service. Scroll the list and tap one to see where it streams and how well it fits each of you.
   The popular list comes from TMDB: its popularity ranking of movies streaming on your services, or its trending-this-week list for all services. It is not Netflix's or Prime's own Top 10, which they don't offer to apps.
7. **Search any movie** (🔍) to see where it streams and how well it fits each of you and both of you, then add it to his, her or both lists, or choose it for tonight.

Filter by mood (including 💘 RomCom: comedies that are also romances) or genre, maximum runtime and decade. **Seen it** and **No thanks** keep movies out of future suggestions.

Default services: Netflix, YouTube TV, Prime Video, Apple TV+, Disney+, Hulu, Paramount+, HBO Max and Peacock. Turn each one on or off in Settings.

## Sharing between two phones

Your lists are saved on your device. In Settings you can export them as a file or a link, and import them on your partner's phone, so you both have the same lists.

## Movie data

Movie details and streaming availability (US) come from [TMDB](https://www.themoviedb.org/). TMDB needs a **free key**:

1. Create a free account at [themoviedb.org](https://www.themoviedb.org/signup).
2. Go to **Settings → API** and copy your *API Key* or *API Read Access Token*.
3. Paste it into Movie Night. It's stored only on your device and sent only to TMDB.

This product uses the TMDB API but is not endorsed or certified by TMDB.

## Keyboard shortcuts (desktop)

| Key | Action |
|---|---|
| `1` / `2` / `3` | For him / for her / both |
| `N`, `→` or `Space` | Next suggestion |
| `B` or `←` | Back |
| `W` or `Enter` | We'll watch this |
| `S` | Seen it |
| `X` | No thanks (not interested) |
| `I` | More about this movie (fit scores) |
| `F` | Filters |
| `R` | Shuffle |
| `U` | Undo the last action |
| `/` | Search any movie |
| `T` | Most popular (top 100) |
| `P` / `L` / `,` | Pick / Our movies / Settings |
| `?` | Help |
| `Esc` | Close a panel |

## License

[MIT](LICENSE)
