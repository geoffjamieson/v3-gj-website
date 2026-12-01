---
title: Music Visualizer
tagline: A music player with a visualizer, on an HTTP server I wrote from scratch
order: 2
role: Personal project
dates: Oct – Nov 2026
stack: [TypeScript, Node.js, JavaScript, Web Audio API, Canvas, Electron]
homeStack: [TypeScript, Node.js, Web Audio, Electron]
links:
  - label: GitHub
    url: https://github.com/geoffjamieson/music-visualizer
cover: ../../assets/case-studies/music-visualizer/mv-full.png
heroVideo: /videos/music-visualizer/mv-demo.mp4
heroLabel: The music visualizer playing a song, switching the EQ to Bass and skipping to the next track
---

Music Visualizer is a desktop music player for my own library, with a visualizer that reacts to the music and a look inspired by 2000s players like Winamp. Underneath it is an HTTP server I wrote by hand on Node's raw TCP sockets, with no Express and no `node:http`.

## Why I built it

I wanted to understand what frameworks like Express actually do under the hood. So I started with a tiny HTTP server on raw sockets and grew it into something I'd want to use. I collect music and keep my own library instead of streaming, so a player for that library, with visuals that move to it, was the obvious thing to build.

## My role

I wrote the server and the music library myself, along with the first version of the player page and its spectrum. For that part I used Claude as a teacher, asking for hints and code reviews while I wrote the code.

For the last stretch, I took it to the finish line with Claude Code. I planned the layout from early-2000s player skins, chose and steered the look from Claude's mockups, and made the structure and scope calls. Claude Code then built the interface, the EQ and the Electron Mac app from that direction. The README on GitHub says which parts are which.

## How I built it

- **An HTTP server from raw TCP.** It parses each request by hand, waits for request bodies that arrive in several pieces, and answers range requests with `206 Partial Content`, which is what makes seeking through a song work. Files stream in chunks instead of loading whole.
- **A hand-written router and JSON API.** A table of routes replaced a growing chain of if statements, with each route in its own file. The API sets the music folder and lists the library, and it checks every input, so a bad request gets a `400` instead of crashing the server. Paths are checked too, so nothing outside the music folder can be read.
- **ID3 tags parsed by hand.** The server reads only the tag bytes at the start of each MP3 to get the title, artist, album and track, decoding the text as latin1, UTF-16 or UTF-8 depending on what the tag says.
- **A spectrum on a log scale.** The first visual sends the audio through a Web Audio analyser and groups its frequency bins into third-octave bars, so bass and treble get equal room, the way ears hear them.

From my plan, Claude Code built the rest, which covers the player's pod and its panels as draggable windows, the meters and oscilloscope, a 10-band EQ, the visualizer, `.m3u8` playlists and the Electron app.

<div class="shots">

![The player's pod, with the time, the song title and its bitrate, sample rate and stereo readouts on a teal glass lens](../../assets/case-studies/music-visualizer/mv-pod.png)

![The Info and EQ panel, with the live spectrum and its peak dots behind the EQ sliders, an oscilloscope and left and right level meters](../../assets/case-studies/music-visualizer/mv-info-eq.png)

![The Visualizer panel, a soft glow driven by the bass, mids and treble](../../assets/case-studies/music-visualizer/mv-visualizer.png)

![The Playlist panel, with the current song lit and a small equalizer in place of its number](../../assets/case-studies/music-visualizer/mv-playlist.png)

</div>

## Outcome

- Finished and installed on my Mac as an app, playing my own library.
- The code is public on GitHub, with a README that separates what I wrote from what Claude built.

## What I learned

Writing the server showed me how HTTP actually works. Seeking only works with range requests, TCP can split one request across several packets, and a path has to be decoded before it's checked for safety. I also learned what I enjoy most. The server, the routes and the API had me hooked, more than low-level audio data or visual design, so the next project I'm planning leans into the back end and databases.
