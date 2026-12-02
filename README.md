# React Music Player

A music player web app built with React and styled-components. It plays a bundled playlist with album art and track details.

**Live demo:** https://music-payer-react-app.vercel.app/

![Screenshot of the music player](./screenshot.png)

## Features

- Play and pause the current track
- Skip forward and back through the playlist
- Album art, song title and artist for the current track
- "Upcoming Song" preview of the next track
- Icons from Font Awesome

## Tech stack

React 18, Create React App (`react-scripts` 5), styled-components, Font Awesome, HTML5 `<audio>`.

## Getting started

Requires Node.js 18+.

```bash
git clone https://github.com/findmakram/react-music-player.git
cd react-music-player
npm install
npm start          # http://localhost:3000
```

| Script | Description |
| --- | --- |
| `npm start` | Start the dev server |
| `npm run build` | Production build in `build/` |
| `npm test` | Run tests in watch mode |

## Adding songs

1. Put the MP3 in `public/songs/` and the cover image in `public/songs_images/`.
2. Add an entry to `src/data/songsData.js` with `title`, `artist`, `album`, `img_src` and `src`.

## Project structure

```
public/songs/         Audio files
public/songs_images/  Cover art
src/components/       Player, PlayerControls, PlayerDetails and their styles
src/data/songsData.js Playlist
```

## Credits

The bundled tracks belong to their respective artists and are included for demo purposes only.

## Author

Makram Ibrahim: [findmak.com](https://www.findmak.com) · [GitHub](https://github.com/findmakram) · [LinkedIn](https://www.linkedin.com/in/mak-ibrahim/)
