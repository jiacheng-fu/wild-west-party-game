# Wild West Party Game — HowdyHack 2024

A live-multiplayer, western-themed party game built in 24 hours at HowdyHack 2024 (Texas A&M University). Players join a shared lobby with a room code from their own devices and play through fast rounds of drawing and prompt challenges, with AI-generated imagery in the mix.

> This is my fork of the original team repo, [JadonLee8/HH24Westwood](https://github.com/JadonLee8/HH24Westwood), kept here to showcase my part of the work.

## How it works

- **Frontend** — Next.js + TypeScript: host/join lobby flow, an in-game frame system that sequences each round's scenes, a drawing canvas, and the shared game UI
- **Backend** — Python: lobby management and AI image generation

## Team & my role

Built with [JadonLee8](https://github.com/JadonLee8) and [zanbowie138](https://github.com/zanbowie138).

I worked on the frontend: the frame/scene sequencing that moves every connected client through the game's states together, transitions between scenes, player input components, and UI.
