# MovieInfo

A movie explorer built with plain HTML, CSS and JavaScript (no framework) on top of the [TMDB](https://www.themoviedb.org/) REST API.

**Live:** https://danish-faisal.github.io/movieinfo/

## Features
- Popular movies on the home page, with search by title.
- Genre filter tags: select several genres, highlight the active ones, and clear them with one button.
- Pagination with previous and next buttons that disable at the ends and scroll the results back into view.
- A **Know more** overlay that loads a movie's trailers and clips and plays them as embedded YouTube videos in a carousel with arrows and a position indicator. Closing the overlay stops the video.
- A movie detail page (`movie.html`) with budget and revenue formatted as thousands, millions or billions.
- Ratings coloured by score, and a "No results found" state.

## How it works
`js/main.js` (about 430 lines) calls the TMDB API with `fetch`:
- `discover/movie` for the home page and the genre filters
- `search/movie` for searches
- `movie/{id}` for the detail page
- `movie/{id}/videos` for the trailer overlay

The site is static and hosted on GitHub Pages. It uses the Bootswatch "Cyborg" Bootstrap theme.

## Run locally
Open `index.html` in a browser, or serve the folder with any static server (for example `npx serve .`).

## Notes
- Because the site is static and has no server, the TMDB API key is in the client code. A TMDB v3 key gives read access to public movie data only. A production app would call TMDB through a small backend proxy instead.
- Built in two stages. In November 2021 I started from a search-and-details movie app. In January 2022 I combined it with a second movie app (genre tags, pagination, trailer overlay) and extended it with my own fixes: resetting filters on a new search, pagination button states, stopping the video when the overlay closes, and making the overlay responsive.
- This product uses the TMDB API but is not endorsed or certified by TMDB.
