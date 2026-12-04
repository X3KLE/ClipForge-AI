# ClipForge AI

Drop in hours of gameplay. Get back a kill montage, cut to the beat.

**Made by [X3KLE](https://github.com/X3KLE)** · about 4,900 lines of JavaScript · 75 automated tests, all passing

![ClipForge AI's editor](images/editor.png)

## What it makes

![Clip from a montage ClipForge made](videos/montage-clip.gif)

*Part of a montage ClipForge made from my Black Ops clips. For this page I cut it down, removed the sound and blurred other players' names. [Sharper video](videos/montage-clip.mp4)*

## How it works

![ClipForge's four steps: listen, confirm, pick music, cut](images/how-it-works.png)

### 1. It listens for fights

Watching hours of video is slow, so ClipForge listens instead. It goes through the sound 16 thousandths of a second at a time, looking for noises that are short, loud and rough like gunshots. Musical sounds, such as menu clicks and coin pickups, are thrown out.

Everything is compared with that recording's own background noise, so a very quiet game and a very loud one both work. Shots are grouped into bursts and fights, and the end of each burst is a possible kill.

### 2. AI checks the kills (optional)

Sound can't tell your kill from your death. So the best 20 to 30 moments are cut into one short, numbered video and sent to Google's Gemini in a single request. It says which are really your kills, and when. Each time is then snapped to the nearest real gunshot.

If the free limit runs out, ClipForge says so and carries on with what it found by itself.

### 3. It reads the music

Each song is checked for its tempo, its beats, where each bar starts and where the drop hits. ClipForge picks the best match for your style, from your own folder or from free Creative Commons tracks, and saves the credits next to the video.

### 4. It plans the edit

Each clip gets a wind-up, the kill and what happens after. Clips come from different recordings and fights, build in intensity, and save the best for last. Every cut lands on a beat. If there aren't enough good moments, you get a shorter video instead of filler.

### 5. It renders the video

- 1080p at 60 fps, using the graphics card when it can
- Zoom and flash on kills, shake on multi-kills, and slow motion at the end
- Game sound evened out between recordings, with the music dipping under gunfire
- Final volume set to −14 LUFS, a common level for online video
- Wide, vertical and square versions

Afterwards you can reorder clips, swap one for the next best moment, or try another song. ClipForge remembers its analysis, so it doesn't scan again.

| Add your recordings | Settings |
|---|---|
| ![Four recordings ready to scan](images/recordings-loaded.png) | ![Gemini and music settings](images/settings.png) |

## How I know it works

The tests make their own footage and music. They place gunshots at known times and build songs with a known tempo and drop, then check that ClipForge finds them. They also render real videos from start to finish.

## Good to know

- Everything except the optional Gemini check runs on your own PC. Downloading free music needs the internet.
- Without Gemini it finds fights well, but can't tell your kills from your deaths.
- It needs recordings with game sound.

## Built with

Electron, JavaScript, FFmpeg and Google Gemini. The sound and beat analysis was written for this project, not taken from a library.

---

Made by [X3KLE](https://github.com/X3KLE), with help from AI coding tools including Claude. The code is private; this page is a showcase. See [all my projects](https://github.com/X3KLE/X3KLE).
