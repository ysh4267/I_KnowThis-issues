<a href="https://iknowthis.vercel.app/"><img src="img/Title.png"/></a>
<div align = center>

[![Badge React]][React]
[![Badge Vite]][Vite]
[![Badge PeerJS]][PeerJS]
[![Badge ReactRouter]][ReactRouter]

[![Badge Vercel]][Vercel]
[![Badge Wakatime]][Wakatime]

[![Badge Version]][Version]

---
</div>

# I Know This

## About

**I Know This** is a multiplayer web game where players guess song or video titles from short audio/video clips.
Questions are served via YouTube embeds or direct audio files, with real-time competitive play powered by WebRTC (P2P).

### Getting Started

1. Visit the site and select **Create Game** or **Join Game**.
2. Enter a nickname and either create a room or join one with an invite code.
3. The host selects a question set, configures game settings, and starts the game.

### Requirements

- Modern web browser (Chrome, Edge, Firefox, etc.)
- Network environment that supports WebRTC

## Features

- **Multiplayer** — Up to 8 players compete in real-time via invite codes
- **YouTube / Audio file support** — Questions from YouTube embeds or direct audio URLs
- **Custom question sets** — Create your own and share via cloud (JSONBlob)
- **Question library** — Built-in K-POP pack and local storage library
- **Hint system** — Auto-display hints after a configurable delay
- **Fuzzy matching** — Answer validation with alias, spacing, and case-insensitive matching
- **Mid-game join** — New players can join during an ongoing game
- **Lobby chat** — Real-time chat while waiting in the lobby

## Tech Stack

- **[React] 19** — UI framework
- **[React Router DOM][ReactRouter] 7** — Client-side routing
- **[PeerJS] 1.5** — WebRTC P2P networking
- **[Vite] 6** — Build tool & dev server
- **[YouTube IFrame Player API][YouTubeAPI]** — Video clip playback
- **[JSONBlob]** — Cloud storage for custom question sets
- **[Noto Sans KR][GoogleFonts]** — Web font (Google Fonts)
- **[Vercel]** — Deployment

## Copyright

### Third-Party Licenses & Services

All open-source libraries used in this project ([React](https://github.com/facebook/react/blob/main/LICENSE), [React Router](https://github.com/remix-run/react-router/blob/main/LICENSE.md), [PeerJS](https://github.com/peers/peerjs/blob/master/LICENSE), [Vite](https://github.com/vitejs/vite/blob/main/LICENSE)) are distributed under the **MIT License**. [Noto Sans KR](https://fonts.google.com/noto/specimen/Noto+Sans+KR/license) is provided under the **SIL Open Font License 1.1**.

- **YouTube IFrame Player API** — Compliant with [YouTube ToS][YouTubeTOS] and [YouTube API ToS][YouTubeAPITOS]. Videos are only embedded via the official IFrame API — no downloading or redistribution.
- **JSONBlob** — Free public REST API for storing/loading user-generated JSON data.
- **Google Fonts** — All fonts are provided under open-source licenses.

### Content Copyright

- **Music metadata (song titles, artist names)**: Song titles and artist names included in built-in question sets are factual information and not subject to copyright protection.
- **YouTube videos**: Copyright of the videos belongs to their respective owners. This project only embeds them legally via the official YouTube IFrame Player API — no downloading, copying, or redistribution.
- **User-generated questions**: Copyright of custom question sets created by users belongs to those users.

## License

The source code of this project is distributed under the [MIT License][License].

<!---------- { Summary } ---------->
[Getting-Started]: #getting-started
[Features]: #features
[Tech-Stack]: #tech-stack
[Copyright]: #copyright

<!---------- { Links } ---------->
[License]: LICENSE
[React]: https://react.dev/
[ReactRouter]: https://reactrouter.com/
[PeerJS]: https://peerjs.com/
[Vite]: https://vite.dev/
[YouTubeAPI]: https://developers.google.com/youtube/iframe_api_reference
[GoogleFonts]: https://fonts.google.com/noto/specimen/Noto+Sans+KR
[JSONBlob]: https://jsonblob.com/
[Vercel]: https://vercel.com/
[YouTubeTOS]: https://www.youtube.com/t/terms
[YouTubeAPITOS]: https://developers.google.com/youtube/terms/api-services-terms-of-service
[Wakatime]: https://wakatime.com/badge/user/596868a4-ced8-49eb-8108-1dab04fa6ed6/project/5cff177a-fe9d-4436-8ad7-0b20e1feabaa
[Version]: https://github.com/ysh4267/I_KnowThis

<!---------- { Badges } ---------->
[Badge React]: https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white
[Badge Vite]: https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white
[Badge PeerJS]: https://img.shields.io/badge/PeerJS-1.5-orange?logo=webrtc&logoColor=white
[Badge ReactRouter]: https://img.shields.io/badge/React_Router-7-CA4245?logo=reactrouter&logoColor=white
[Badge Vercel]: https://img.shields.io/badge/Vercel-Deployed-000000?logo=vercel&logoColor=white
[Badge Wakatime]: https://wakatime.com/badge/user/596868a4-ced8-49eb-8108-1dab04fa6ed6/project/5cff177a-fe9d-4436-8ad7-0b20e1feabaa.svg
[Badge Version]: https://img.shields.io/github/package-json/v/ysh4267/I_KnowThis?color=blue&label=version
