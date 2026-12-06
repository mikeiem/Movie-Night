# Movie Night

**Stop scrolling, start watching.** Movie Night helps two people pick a movie they'll both enjoy, from the streaming services they already have.

**▶ Live app: https://mikeiem.github.io/Movie-Night/**

It's one self-contained `index.html` file (HTML, CSS and JavaScript together), with nothing to install and no build step. It's made for the iPhone: open the link in Safari, tap **Share → Add to Home Screen**, and it works like an app. It runs on desktop browsers too.

## How it works

1. **Each of you lists movies you've liked** (and, if you want, ones you disliked or have already seen).
2. **Choose who it's for:** *For him*, *For her*, or *Both of us*. In *Both* mode, movies that fit both of your tastes rank first.
3. **Get suggestions** that are streaming on your services right now, each with the poster, year, runtime, rating, genres, plot, where to watch it, and *why* it was picked (for example "because you both liked Inception").
4. Tap **Watch this**, **Not tonight**, **Seen it** or **Not interested**. Filter by mood or genre, maximum runtime and decade.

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
| `W` or `Enter` | Watch this |
| `N` or `→` | Not tonight |
| `S` | Seen it |
| `X` | Not interested |
| `F` | Filters |
| `R` | Shuffle |
| `U` | Undo the last action |
| `P` / `L` / `,` | Pick / Our movies / Settings |
| `/` | Search movies |
| `?` | Help |
| `Esc` | Close a panel |

## License

[MIT](LICENSE)
