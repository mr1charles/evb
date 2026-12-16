# Prompt for a Claude Code session on my computer (folder: next_gen_football)

Paste everything below the line into a Claude Code session started inside the `next_gen_football` project folder.

---

You are working in my Godot soccer game, **Next Gen Football**, in this folder. Your job is a full animation and menu upgrade so the game feels finished and not choppy. Work only inside this project folder.

## About the game (from the shipped web build; check against the real source)
- Godot game with a web export. The web build is at https://mr1charles.github.io/next-gen-football-web/ (repo github.com/mr1charles/next-gen-football-web, build files only, no source).
- File names seen in the shipped build. The real source may differ, so read the project first and trust what you find:
  - `scripts/actors/`: `char_anim.gd`, `character.gd`, `player_model.gd`, `real_body.gd`, `smooth_body.gd`, `smooth_head.gd`
  - `scripts/match/`: `agent.gd`, `dribble_test.gd`, `match.gd`, `match_audio.gd`, `match_cam.gd`, `match_flow.gd`, `match_hud.gd`, `phase2_test.gd`, `pitch.gd`, `pitch_match.gd`, `scenarios.gd`, `sim.gd`
  - `scripts/ui/`: `career.gd`, `creator.gd`, `cutscene_view.gd`, `menu.gd`, `player_preview.gd`, `progress.gd`, `ui.gd`
  - `scripts/core/`: `cutscene_manager.gd`, `db.gd`, `fx.gd`, `game.gd`, `prog.gd`, `stage.gd`, `weapon_models.gd`
  - `scripts/main.gd`
- Things the game already has: player stats (passing, long passing, through balls, ball control, close control, movement control, stamina), a large catalogue of player skills each with a description and a "counter", skill ids such as curve_master, knuckleball, thunder_strike, volley_king, acrobatic_finish, precision_chip, no_look_pass, thread_the_needle, maestro_360, ankle_breaker, ghost_sprint, explosive_start, second_wind, rising_phoenix, miracle_save, guardian_dive, lightning_reflex, iron_tackle, wall_of_steel, perfect_intercept, deadeye, one_on_one_master. Replay camera angles: behind, front_low, goal_line, high_follow, low_side, orbit. A career screen, a character creator, cutscenes, and an existing `dribble_test.gd` (use it as a starting point for testing dribbling).
- Before changing anything, read `char_anim.gd`, `smooth_body.gd`, `dribble_test.gd`, `menu.gd`, `player_preview.gd` and `match.gd` to see how animation, dribbling and menus work now. Summarize what you find in a short note and then proceed.

## Setup and safety
- Back up the whole project first (a git branch/tag if it is a git repo, plus a copy of the folder next to it). Tell me exactly where the backup is.
- Never delete anything, never `rm -rf`, and only touch this project folder.
- Do not publish, push, or message anyone. Do not overwrite the live web build. If a web export is needed for testing, export to a local folder.
- Keep going automatically through the phases below and pick the best option yourself. Only stop and ask before deleting something, spending money, or messaging people.
- Don't break the career/story, drills, stats, saves, or the smooth playing feel I liked. Old saves must still load.
- For visual checks, run the game headless-with-render or use Godot Movie Maker mode (`--write-movie`) and save screenshots/frames to a `proof/` folder.

## The spec

ok the soccer game needs a full animation and menu upgrade so it actually feels finished and complete, not choppy. right now the main menus aren't immersive enough, the running animations look like walking with a ball in front of them, and the dribbling doesn't look like real dribbling. fix all of that properly, don't just tweak speeds.

MAIN MENUS, MAKE THEM IMMERSIVE:
- home screen feels alive: players idle with breathing/bouncing animation, ball rolling, stadium/facility background with depth, lights, crowd or training ground atmosphere, day/night or match-day vibe.
- menu buttons react: hover/touch grows, glows, sound, smooth slide/fade between screens, no hard cuts, no blank screens.
- character select shows the player big with their stats, pose animation, ego aura effect, name and role, switching characters animates instead of teleporting.
- every screen has the same polished style, bright colors, clean text, nothing clipped, nothing overlapping, labels match the scene they're on.
- loading/transition screens with a ball animation or player running across, so it never feels frozen.

RUNNING ANIMATION, THIS IS THE BIG ONE:
- right now they walk with a ball floating in front of them. redo it so they actually RUN: leaning forward, arms pumping opposite to legs, knees driving up, feet pushing off the ground, body bobbing, hair/clothes moving, speed lines or dust when sprinting.
- ball stays close to their feet like real dribbling: small touches, ball rolls and spins in the direction it's moving, touches alternate feet, ball speeds up and slows down with the player, never floats, never clips through legs, never lags behind like it's on a string.
- different speeds look different: jogging, sprinting, and full ego sprint with aura, each with its own stride and ball touch distance. sprinting = bigger touches, ball pushed further ahead. close control = tiny touches, ball glued to feet.
- turning with the ball: player plants a foot, body turns, ball changes direction with a touch, no sliding or moonwalking. stopping: ball stops under their foot, player settles, idle animation takes over smoothly.
- every character runs a bit different, their own style and speed, not the same animation copied on everybody.

DRIBBLING AND SKILLS:
- real dribble moves with animations: stepovers, body feint, chop turn, nutmeg, rainbow flick, elastico, speed burst past a defender. each one different, ball and feet actually doing the move, defender reacts, stumbles or gets sent the wrong way.
- training drills and matches use the new running/dribbling everywhere, no old walking animation left anywhere in the game. check every screen and mode.
- shooting: run-up, plant foot, leg swings through, ball flies with spin, net ripples. passing: inside foot, ball rolls to teammate, teammate controls it with a first touch. tackling/stealing: slide or poke tackle animation, ball pops loose.
- goalkeeper dives properly, catches or parries, doesn't just slide sideways standing up.
- celebrations after goals, each character their own, crowd/camera reaction, then back to kickoff smoothly.

SMOOTHNESS EVERYWHERE:
- fix the choppiness: consistent frame rate, easing on every movement, no teleporting, no characters clipping through each other, ground shadows under everybody so they look planted on the pitch, z-order correct so players pass in front/behind each other properly.
- camera follows play smoothly, zooms on big moments like a shot or skill move, shakes slightly on goals, never jerks.
- touchscreen AND buttons both work for every drill and match, like i asked before, test both.
- sound: kick, dribble touches, crowd, whistle, menu clicks, goal cheer. no silent screens.

KEEP WHAT WORKS:
- don't break the career/story, drills, stats, saves, or the smooth playing feel i liked. backup before you change anything, tell me where, never delete, never rm -rf, only this project.
- keep going automatically through menus, then running/dribbling, then skills/shooting/keeper, then polish. don't stop to ask me, pick the best option. only stop before deleting, spending, or messaging people.
- update the one spreadsheet: every animation and menu you upgraded, before/after, where to see it. (If you can't tell which spreadsheet I mean, create `UPGRADE_LOG.csv` in the project folder with those columns and tell me; I'll move it.)

PROOF:
- short clips or frame sequences: main menu, character select, a player sprinting with the ball close control, sprinting with big touches, a stepover/nutmeg beating a defender, a shot and goal celebration, keeper dive.
- screenshots of every menu screen.
- test results, buttons-only play and touchscreen play both tested, old save still loads.
- honest list of anything still choppy or not tested.

don't report back until the menus feel immersive and running with the ball actually looks like running and dribbling, everywhere in the game.

## Order of work
1. Backup, then read the current animation, dribble and menu code and write the short note.
2. Menus and transitions, with screenshots of every screen.
3. Running and dribbling (stride cycle, ball touches, turning, stopping, per-character style), using `dribble_test.gd` to check it.
4. Skills, shooting, passing, tackling, keeper, celebrations.
5. Smoothness, camera, shadows, sound.
6. Proof, the log, and an honest report of what is still rough or untested.
