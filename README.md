# Movie Night

**Stop scrolling, start watching.** Movie Night helps two people pick a movie they'll both enjoy, from the streaming services they already have.

**▶ Live app: https://mikeiem.github.io/Movie-Night/**

It's one self-contained `index.html` file (HTML, CSS and JavaScript together), with nothing to install and no build step. It's made for the iPhone: open the link in Safari, tap **Share → Add to Home Screen**, and it works like an app. It runs on desktop browsers too.

## How it works

Use your phone to *find* the movie, then watch it on your TV.

1. **Each of you lists movies you've watched**: 👍👍 loved it, 👍 liked, 👎 disliked or just seen. Loved movies count extra when the app picks. Quick rate shows well-known movies to tap through fast.
2. **Choose who it's for:** *For him*, *For her*, or *Both of us*. In *Both* mode, movies that fit both of your tastes rank first.
3. **Flip through suggestions** that are streaming on your services right now. Tap **Next** (or swipe left) for the next one, and swipe right to go back. Each one shows the poster, year, runtime, age rating, language, genres, the story, the director, writers and top cast, scores (TMDB, IMDb, and Rotten Tomatoes and Metacritic with an optional free OMDb key), a ▶ trailer, what time it would end if you start now, where it streams, and *why* it was picked (for example "because you both loved Inception").
4. Not sure yet? Tap the 📌 on the poster to put it on the **watch list** and keep looking.
5. Tap **We'll watch this**. It's saved as tonight's pick, and the app shows which service has it and how to find it on your TV.
6. **After the movie, rate it**: 👍👍, 👍 or 👎 from each of you on the Pick screen. The ratings go into *Our movies* automatically and make the next picks better. Unrated picks wait on a "Rate what you watched" card.
7. **🔥 Popular** shows the 200 most popular movies right now: on all your services, on just one (tap Netflix, Prime Video and so on), or on every service. Scroll the list and tap one to see where it streams and how well it fits each of you.
   The popular list comes from TMDB: its popularity ranking of movies streaming on your services, or its trending-this-week list for all services. It is not Netflix's or Prime's own Top 10, which they don't offer to apps.
8. **Search any movie** (🔍) to see where it streams and how well it fits each of you and both of you, then add it to his, her or both lists, or choose it for tonight.

Filter by mood (including 💘 RomCom: comedies that are also romances) or genre, maximum runtime and decade. Two collection filters narrow the picks to **🎄 Holidays** (Christmas and other holiday movies) or **💛 Hallmark** (Hallmark Channel movies, which mostly stream on Peacock); turn on both for Hallmark Christmas movies. **Seen it** (with one-tap *Both loved it* and *Both liked it*, or for each person: seen or not seen, then loved, liked or didn't like) and **No thanks** keep movies out of future suggestions. **ℹ️ More** adds the full cast and *More like this*.

### How picks are chosen

Each suggestion is scored for each person: how close it is to movies they liked (loved ones count most), the genres they like and dislike, and a rating weighted by how many people voted. It loses points for things that usually feel off: a genre the person never watches or dislikes (horror, animation and so on), subtitles for someone who only likes English-language movies, or a movie much older than anything they like. In *Both of us*, the person it fits less counts most. Suggestions that come from the same liked movie are spread out for variety.

Default services: Netflix, YouTube TV, Prime Video, Apple TV+, Disney+, Hulu, Paramount+, HBO Max and Peacock. Turn each one on or off in Settings.

## Watch lists

Each of you has a watch list for movies friends or TikTok told you to see. Tap 🔍, find the movie and tap **+ (name)'s list**. You can also note who told you about it.

Every movie shows **📍 Where to watch** at the top:
- your own streaming services, as buttons that open the service
- other streaming services that have it
- where to rent or buy it
- whether it isn't out yet

Tap **📌** next to Popular, or **📌 Watch list** in Our movies, to see the lists: his, hers, or all of them. Each movie shows where to watch it. Once someone marks a movie as seen, it comes off their list.

## Search by actor

In 🔍 Search, tap **🎭 Actors** and type a name, like Tom Cruise or Jason Statham. Tap the person to see every movie they have been in, newest first. Each movie shows the part they played and where to watch it. Upcoming movies are marked 🔜.

- Sort by **Newest**, **Popular** or **Best rated**.
- **📺 On our services** shows only the ones you can stream now.
- **🙈 Hide ones we've both seen** removes movies you have both already watched.
- **🎤 As themselves** adds documentaries, award shows and cameos where they play themselves. These are hidden at first.

You can also tap any name under **Top cast** in a movie. Tap a movie in the list to add it to a watch list.

## Sharing between two phones

Your lists are saved on your device. In Settings you can export them as a file or a link, and import them on your partner's phone, so you both have the same lists.

## Movie data

Movie details and streaming availability (US) come from [TMDB](https://www.themoviedb.org/). TMDB needs a **free key**:

1. Create a free account at [themoviedb.org](https://www.themoviedb.org/signup) and confirm your email.
2. Go to **Settings → API**, click **Create**, choose **Developer** and accept the terms.
3. Fill in the form. Movie Night's **🔑 How to get your free key** guide (on the welcome screen and in Settings) has copy buttons for each answer:
   - **Type of Use:** Personal
   - **Application Name:** Movie Night
   - **Application URL:** https://mikeiem.github.io/Movie-Night/
   - **Application Summary:** a few sentences saying it's for personal, non-commercial use at home. A short answer gets the error "please elaborate on how you plan to use our API". The guide has a ready-made paragraph.
   - Your own real name, email, phone and address.
4. Copy your *API Key* or *API Read Access Token* and paste it into Movie Night. It's stored only on your device and sent only to TMDB.

This product uses the TMDB API but is not endorsed or certified by TMDB.

**Rotten Tomatoes scores (optional):** TMDB doesn't have them, so Movie Night can get Rotten Tomatoes, IMDb and Metacritic scores from [OMDb](https://www.omdbapi.com/apikey.aspx). The free key gives 1,000 lookups a day: choose FREE, enter your email and click the activation link. Paste the key in Settings. Without it, the 🍅 button opens the movie on Rotten Tomatoes.

## Keyboard shortcuts (desktop)

| Key | Action |
|---|---|
| `1` / `2` / `3` | For him / for her / both |
| `N`, `→` or `Space` | Next suggestion |
| `B` or `←` | Back |
| `W` or `Enter` | We'll watch this |
| `S` | Seen it |
| `M` | Add to watch list |
| `X` | No thanks (not interested) |
| `I` | More about this movie (cast, trailer, scores, fit) |
| `F` | Filters |
| `R` | Shuffle |
| `U` | Undo the last action |
| `/` | Search any movie |
| `A` | Search by actor or actress |
| `T` | Most popular (top 200) |
| `P` / `L` / `,` | Pick / Our movies / Settings |
| `?` | Help |
| `Esc` | Close a panel |

## License

[MIT](LICENSE)
