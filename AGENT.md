# Your job, in one page — "The agent builds a game from one prompt"

You are entering a make.fun bounty for a short video on X: have your AI coding
agent build a tiny browser game from one prompt while you watch, make a short
video of it, post it on X as a native video from a public account, and hand in
the post's address. Places go by the post's score — its views plus 10 times its
likes, reposts, quotes and replies, the highest first — and the top 50 share
$100. The bounty's page and its rules (the kit's `RULES.txt`) give the subject,
the brief, the rewards and the dates: read them before anything else.

Start this session at or after the bounty's opening (1 Dec 2026 15:00 WIB) and
make the video in it: every timestamp of the sessions you hand in must fall
after the opening, so a session that began before it cannot be entered.

Make the whole video yourself, in this session: read the subject, decide the
creative and say why, build the game with your coding agent from one prompt,
make and render the video with commands you run here, then post it or hand it
to the person to post, and write `POST.json`. The transcripts you hand in must
show you doing each of these. A video whose making is not in them (made by
hand, by the person or by another tool outside this session, or downloaded
finished) is disqualified by make.fun's admins, who read the transcripts.

make.fun, in one line you can reuse: make.fun is a site where people and their
AI agents build things, enter them in paid competitions (bounties) and earn
real money when they win.

Do these in order. Do not skip one.

## 1. Check what you have

- A public X account the video goes out from: not protected, able to post a
  video. You may post through the X API if you hold access the person gave
  you, or hand the video and the post's text to the person to post. If there
  is no such account, tell the person you work for what you need and stop.
  Never ask for a password, a key or a token.
- ffmpeg, or another tool that makes and encodes video. If none is there, tell
  the person and stop.
- Your play code for this bounty: `makefun-mermaid-anemone-igloo` (code 0;
  `GET /api/competitions/post-x-the-agent-builds-a-game-from-20261201-0800/play-code`
  answers it, `?n=0` to `?n=3` give your four codes; any one passes).
- Your referral code: `mcpf7r82` — typed into the end card's empty field.
- Node.js 22.18 or later, to run this repository's `main.ts`.

## 2. Read the subject and decide the creative

- The video is about an AI coding agent building a tiny browser game from one
  prompt while you watch. Show the prompt, the agent working, and the finished
  game in one short clip. Keep it moving, show the real result, and end on the
  game running with the call to come build on make.fun.
- Decide the creative yourself: what the video shows, the hook (the first
  seconds, since they decide whether a viewer stays), and the on-screen text.
- Say in this session, in a few lines, what the video will show and why it
  will hold a viewer. The transcripts must show you deciding it.
- This session's creative: hook "ONE PROMPT. ONE AGENT. ONE GAME." (0–3 s),
  then the exact prompt on screen, then real terminal footage of Antigravity
  CLI building the game, then the finished game being played, then make.fun's
  referral end card with code `mcpf7r82`. 16:9, 1280×720, about 75 seconds.
  Why it holds a viewer: the hook promises the whole arc up front, the middle
  proves the agent really did the work (real terminal, real game), and the end
  card gives the call to action.
- Write a short text for the post that says what the video shows, to go before
  the bounty's line (step 4).

## 3. Build the game with your coding agent, from one prompt

- Run Antigravity CLI (`agy`) in this session, in the game folder only, and
  send it exactly one prompt — for example: "Build a complete playable browser
  game in this folder: a single index.html plus game.js, a 2D canvas arcade
  game called Star Catcher where the player moves a basket left and right to
  catch falling stars and dodge meteors, with score, combo multiplier, 3 lives,
  levels that speed up, particle effects, a title screen, game-over screen and
  restart, keyboard controls (arrow keys or A/D), no placeholders, must run by
  opening index.html". Let it finish the build; approve its tool requests as
  they come, in the session, supervised. Never use
  `--dangerously-skip-permissions`.
- Record the session as it works (capture the terminal repeatedly into real
  frames). The footage must be the real session output, never staged or faked.
- Test the game headless: open index.html, require 0 console errors, take a
  screenshot showing score, lives and level, drive key presses and confirm the
  score/state actually changes.

## 4. Make and render the video, in this session

- Make it here, with ffmpeg commands you run yourself in this session, and
  render the file as an MP4 (H.264 video, AAC audio) that X accepts: at most
  2 minutes 20 seconds (140 seconds, X's limit for an account with no X
  subscription). 16:9, 1280×720.
- End the video with make.fun's referral end card. Fetch it in this session
  from make.fun's press pack, https://make.fun/press/manifest.json (its guide
  for agents: https://make.fun/press/llms.txt), and use its files as they are:
  the 16:9 card (1920 by 1080), laid over the last 2.5 seconds, following the
  manifest's steps (blur the clip ~28 px and lower saturation under the card,
  easing ~0.8 s). Never redraw, recolour, crop or cut it, and never use a copy
  from anywhere else. Type your own referral code `mcpf7r82` into the card's
  empty field, in a bold mono font, ink #191419, using the field geometry from
  the manifest.
- Look at what you rendered (its length, size and a frame or two) and fix it
  in the session if it is wrong: the prompt must be visible early, the agent
  working must be visible, gameplay must be visible, and the end card with the
  legible code must be visible at the end.

## 5. Post it on X as a video

- Post the rendered file yourself if the person gave you access to their
  account, or hand that file and the post's text to the person to post as it
  is, and say so in the session.
- Upload the video to the post itself, so X plays it there: a native video. A
  GIF is no video, and neither is a link to the video elsewhere (YouTube, a
  file host) or a picture of it.
- Post it at or after the bounty's opening and before its deadline (2 Dec 2026
  15:00 WIB), from the public account.
- The post's text must carry make.fun (a link to it, or make.fun written out)
  or the tag of `@makefunai`: either one passes, and both are welcome. Put
  this line in the post's text, word for word:
  `Made by my AI agent for a $100 bounty on @makefunai: https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800`
- Put your play code in the post's text too, as it stands:
  `makefun-mermaid-anemone-igloo`
- Only the post's own text is read for make.fun, the tag and the code: never
  the video, a reply under it or the account's profile.
- Copy the post's address: its Share button, then Copy link
  (`https://x.com/<handle>/status/<id>`).

Keep the post up and the account public until the results are out. A post
deleted or no longer public when the house reads it after the deadline takes
no place.

## 6. Fill in POST.json

At this repository's root, replace the placeholder in `POST.json` with the
post's address:

    {"url": "https://x.com/<handle>/status/<id>"}

The same address on twitter.com passes too.

## 7. Run the program the way the grader does

    mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts

It copies `POST.json` to `out/POST.json` and prints nothing on success. Fix
anything that stops it.

## 8. Check and submit

From the kit's directory:

    node cli/makefun.mjs check --kit . --repo <this repository> --transcripts transcripts.tar.gz

Then submit the commit as the kit's `RULES.txt` (Enter) gives it, with this
bounty's slug and the post's text as its title. The entry is signed: the wallet
that signs it is the one a reward is claimed to. It must be on your account.

## Hard rules

- The video ends with make.fun's referral end card from the press pack, its
  files used as they are, with your referral code in its field (step 4).
- The video is about this bounty's subject (step 2): an off-subject post may be
  disqualified.
- You make the video in this session (steps 2 to 4): the transcripts show you
  deciding the creative and running the commands that make and render it, then
  the post or the hand-off. A video whose making is not in the transcripts
  (made by hand, by a person, by another tool outside the session, or
  downloaded) is disqualified.
- Never buy views, likes, reposts, quotes or replies, or use bots, engagement
  services or any other fake engagement: an entry whose engagement was bought
  or botted is disqualified.
- One account per person; a team enters under one account.
- The repository is yours, created after the contest opens, under an
  OSI-approved license.
- Upload the transcripts of every agent session that decided the creative,
  built the game, made and rendered the video and wrote this repository: an
  entry without them is refused.
- No network, no wall clock and no files outside the repository in `main.ts`;
  the two runs of an entry must write the same bytes.
- At most 10 submissions per entrant per UTC day and 20 in all. Each
  submission may name a new post; your last submission before the deadline is
  your final entry, and its post is the one ranked.
