# Chess-64

A browser-based video studio that turns famous chess games into narrated, beat-synced 3D videos, plus an autopilot that renders and quality-checks them on a server.

![A game playing in the Neon Heights world with an 80s-broadcast subtitle](screenshots/01-hero-neon-heights.png)
*The Immortal Game (1851) playing in the Neon Heights world, with the narration drawn as an 80s-broadcast subtitle.*

## Overview

I built Chess-64 to make chess videos without a video editor: pick a game, add a song, and the app directs the whole show. It plays the moves on a 3D low-poly board, cuts the camera on the beat of the music, puts a documentary-style narration about the game on screen, and exports an MP4 at 1080p, 1440p or 4K. Everything that makes a video, from the camera plan to the final encode, runs in the browser.

On top of the editor sits a Studio (the "autopilot"): templates that describe which looks a video may use, a render queue served by a headless render worker with an automatic QA check, and the groundwork for publishing to YouTube and learning from the channel's analytics which looks viewers prefer.

The app is a single-user tool for my own channel experiments. It is a private tool reachable only from my own network.

This repository holds the documentation and pictures. The source code is not included.

## Architecture

```mermaid
flowchart LR
  subgraph browser["Browser app (TypeScript, Three.js)"]
    inputs["PGN game + song"] --> director["Director<br/>beat grid + camera plan"]
    director --> timeline["Show.at(t)<br/>deterministic timeline"]
    timeline --> preview["3D preview"]
    timeline --> export["WebCodecs export<br/>H.264 + AAC to MP4"]
  end
  subgraph lxc["LXC 105, Brazilnode1 (Tailscale-only)"]
    app["chess64.service<br/>app, song library, autopilot API"]
    jobs[("Templates + jobs<br/>SQLite")]
    worker["Render worker<br/>headless Chromium + GPU"]
    app --> jobs --> worker
  end
  browser <--> app
  worker -->|"same timeline"| export
```

*Preview, export and the headless render worker all read one deterministic timeline, so what you preview is exactly what renders. The worker uses the host GPU, which took a 4K render from about 0.06 to about 7.7 frames per second.*

## Walkthrough: from a game to a finished video

### 1. Pick a game (or import one)

![Game panel with the playlist and the Import section open](screenshots/02-game-playlist-import.png)
*Game panel: the playlist of games and the three-step Import (game, LLM transcript prompt, transcript).*

The game picker lists 50 historic games, from the Immortal Game (1851) to 2024, grouped by era. Each game ships with a PGN that is checked against a chess engine library and a narration whose facts carry source URLs. Several games can be chained into one film, with a crossfade between them. To use a game of my own, I paste a PGN, a match JSON or a plain move list. The app then builds a prompt I can give to an LLM, and the LLM's JSON reply becomes the narration.

### 2. Add music: tempo and beats are detected

![Music panel showing a song with its detected tempo](screenshots/03-music-bpm.png)
*Music panel after adding a song from the server's library: length, detected 129 BPM, and a field to correct the tempo.*

Songs come from a small library saved on the server, from a local file, or from a YouTube link (downloaded on the server with yt-dlp). When a song is added, the app analyses the audio itself: it builds an onset envelope over three frequency bands, estimates the tempo between 55 and 200 BPM, and runs a dynamic-programming beat tracker so the beats follow a live drummer instead of a rigid grid. If the tempo is off, I type the right BPM. Songs are laid end to end with crossfades, and the playlist loops or is trimmed so the music ends with the game.

### 3. Preview the show

![Preview playing with the timeline open, narration subtitle on screen](screenshots/04-preview-timeline-narration.png)
*Preview at 0:30 with the timeline open: moves, worlds, camera shots, text cards and the song's waveform on one time axis.*

**Preview** plays the show as it will be exported: an intro with the story of the game, every move with think pauses, close-ups and replays, and an ending tour of the final position. The director plans every camera cut on the beat grid. The show is a pure function of time, so the preview and the export render exactly the same frames.

### 4. Choose the look

![Look panel with environment, board style, palette, filter and colour controls](screenshots/05-look-panel.png)
*Look panel: environment, board style, palette, tint, glow, filter, post FX, per-world settings and every colour.*

![Collage mode with two worlds and a transition](screenshots/06-look-collage.png)
*Collage mode: several worlds in one video, switching at chosen moves with a blend length and transition.*

The Look panel picks one of 35 worlds in six groups (Classic, Math, Retro, Analog, City, and "Your own world" from a video), one of 11 board styles, a palette and a tint. Each world has its own settings (neon colour and traffic in Neon Heights, for example). In Collage mode a video moves through several worlds. The switch happens at chosen or random moves, with transitions such as Dissolve, Prism, Glitch or Kaleidoscope.

![Psychedelic lights world mid-game](screenshots/07-world-psychedelic-lights.png)
*Psychedelic lights, mid-game, with the move line at the top and the narration at the bottom.*

![Ocean world](screenshots/08-world-ocean.png)
*Ocean: the board floating on animated water.*

![80s TV world with the VHS 80s filter](screenshots/10-vhs-80s-filter.png)
*80s TV world with the VHS 80s filter: 4:3 tape frame, colour bleed and grain.*

![Yarn board style in the Field world](screenshots/11-board-style-yarn.png)
*Board styles change the pieces and board: here the Yarn set in the Field world.*

### 5. Text and narration

![Text & voice panel with the line editor open](screenshots/12-text-edit-narration.png)
*Text & voice: subtitle position and size, which text appears on screen, the text style, and an editor for each narration line.*

Subtitles can sit at the bottom or top centre, in a corner, or in cinematic bars, in an "80s broadcast" or a classic style. The move line, narration, game title and a match stopwatch can each be turned off, and any narration line can be rewritten. The code also includes an optional spoken announcer (Kokoro text-to-speech running in the browser). It is switched off in the build that runs on this server.

### 6. Control the length and pacing

![Length panel with max length, speed run and the per-move timing table](screenshots/13-length-speed-run-move-timing.png)
*Length panel: a maximum video length, the Speed run mode, and an exact length and pause for every move.*

A full narrated show of the Immortal Game runs about 9 to 10 minutes. With a maximum length set, the app first drops the narration between moves (keeping the intro and ending), then shortens pauses, and never drops a move. **Speed run** plays only the moves, back to back, at 0.1x to 10x. The Move timing table sets any single move's length and the pause after it.

### 7. Fine-tune on the timeline

![Timeline with a Black and white filter clip selected and its inspector](screenshots/14-timeline-filter-clip.png)
*Timeline editor: a filter clip added at the playhead, with strength, length, fades and beat nudging in the inspector.*

The timeline works like a video editor. Cuts, captions and filter clips can be dragged and trimmed, and they snap to beats, moves and the playhead. Lanes cover games, moves, worlds, shots, effects, filters, camera keys, text and music. The buttons along the bottom add a cut, a fade, a caption, a title, a filter, a world mix or a camera key at the playhead. Undo and redo cover every edit, and keyboard shortcuts cover the common ones.

### 8. Export

Export settings sit in the Project menu: 1080p (about 72 MB per minute), 1440p (about 106 MB/min) or 4K (about 190 MB/min), always 30 fps, H.264 with AAC audio, plus optional captions (.srt), YouTube chapters and a thumbnail. The export renders frame by frame on the same clock as the preview, encodes with the browser's WebCodecs and streams the file to disk. Projects save as a `.chessvoid.json` file that records the game, the whole look and the songs by name and SHA-256. Reopening a project asks for the songs again and checks that they match. I did not start an export for this documentation; the headless browser used for the screenshots has no H.264 encoder and marks every size "not supported here".

## Studio: the autopilot

The Studio page is a second front end for producing videos without sitting at the editor.

![Studio Templates tab with the Retro night template](screenshots/15-studio-templates.png)
*Templates: which worlds a randomly generated video may use and how often, with each world's own options below.*

A template lists the allowed worlds (with weights), board styles, filters, text styles and every per-world setting. Four templates are built in: Everything, Clean classic, Retro night and Math trip. "Roll a sample" draws a random recipe from a template and opens it in the editor. Publishing profiles hold the title templates, description sections, tags, thumbnail style, schedule (with time zones) and whether a human approves each upload.

![Render queue with finished 4K test clips and one playing](screenshots/16-studio-render-queue.png)
*Queue: rendered jobs with frame progress and QA results; a finished 4K test clip playing in the page.*

Jobs in the queue are rendered by a separate worker service. It opens the normal app in headless Chromium and drives the same export code a person's click would, so the autopilot cannot drift from the editor. While it renders, a QA bot samples every exported frame (brightness, variance, a perceptual hash) and compares it to what the show planned for that frame. A sudden change where no cut was planned is flagged as a glitch. The audio is checked too: the top job here passed with a warning about clipped samples. Each job can be played, opened in the editor, or its log read.

![YouTube connection tab](screenshots/17-studio-youtube.png)
*YouTube: the form that connects a channel through a Google OAuth client, with a button to pull analytics.*

The YouTube side covers OAuth with token refresh, resumable chunked uploads, a quota ledger that guards the 10,000-unit daily limit, and a daily pull of analytics and comments. Comments are sorted into questions, requests, praise and complaints, by a language model when an API key is saved and by keywords otherwise. Nothing is ever posted back. So far this part has been tested only against a mock YouTube server; the channel is not connected yet, so the Library, Analytics and Comments tabs are empty.

The learning loop scores each published video from its average view percentage, click-through rate and views compared with the channel median. Gaussian Thompson sampling turns those scores into weights that the randomizer multiplies with the template's own weights. A floor keeps every allowed option in play.

## How it works

- **Front end.** TypeScript, Vite and Three.js. The code is split into pure modules (PGN and match parsing, audio analysis, the director that builds a show from a game and a beat grid, broadcast text) and a thin UI layer that holds the state. `Show.at(t)` returns the full frame state for any time `t`, so preview, export and the render worker all share one deterministic timeline.
- **Rendering.** Each world is a self-contained environment module with its own lights and settings. Readability rules (contrast of subtitles and pieces against every world, computed in CIE L\*a\*b\*) run as unit tests over every preset. Subtitles and the move line are drawn into the stage canvas itself, so they end up in the exported video.
- **Export.** Frames are rendered at the chosen size on the show clock, encoded with WebCodecs (H.264 + AAC) and muxed to MP4 in the browser.
- **Server.** `chess64.service` (systemd) serves the built app, with COOP/COEP headers for cross-origin isolation. The same server hosts the song library, a YouTube audio import and the autopilot API, which stores templates and jobs in SQLite.
- **Render worker.** `chess64-autopilot.service` runs the queued jobs one at a time in headless Chromium. The host's AMD integrated GPU is passed into the container (`/dev/dri/renderD128`), and the worker uses Vulkan when it is present. That took a 4K30 render from about 0.06 to about 7.7 frames per second.
- **Hosting.** Unprivileged Ubuntu 24.04 LXC 105 on Proxmox node Brazilnode1 (4 vCPU, 8 GB RAM, 100 GB disk). Tailscale Serve publishes the app over HTTPS on the tailnet only.

## Development and testing

Each feature is developed in its own Git worktree, on its own branch and its own dev-server port, so parallel features never touch each other's files. Nothing is merged until it passes a quality gate (`npm run gate`: typecheck, lint, unit tests and stress tests). The gate runs again at merge time, before the main branch is fast-forwarded. Heavy test runs share a lock so they do not overload the machine.

The project's code repository has about 1,000 commits, over 200 unit test files and a Playwright end-to-end suite. The autopilot was developed as five parallel workstreams (core, render worker, publishing, YouTube, review) and merged into one branch.

## Tech stack

`TypeScript` · `Vite` · `Three.js` · `WebCodecs` · `mp4-muxer` · `Web Audio` (own tempo and beat tracking) · `chess.js` · `zod` · `kokoro-js` (optional voice) · `SQLite` · `Node.js` · `headless Chromium` (render worker) · `Vulkan` (iGPU passthrough) · `yt-dlp` · `YouTube Data and Analytics APIs` · `LLM API` (optional comment sorting) · `Vitest` · `Playwright` · `ESLint` · `systemd` · `Tailscale Serve` · `Proxmox LXC (Ubuntu 24.04)` · `git worktrees`
