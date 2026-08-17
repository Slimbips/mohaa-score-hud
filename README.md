# OpenMoHAA team score HUD

Custom Allies / Axis score panel for [OpenMoHAA](https://github.com/openmoh/openmohaa) (Medal of Honor: Allied Assault).

- Team icons, scores, **SCORE** label, **ROUND TIME**
- Scores use the same digit sprites as the [health HUD](https://github.com/Slimbips/mohaa-health-hud) (`13×26`)
- Allies always left, Axis always right (same on every client)

Requires your own copy of the game. This repo is **only** the HUD overlay — no Pak files or game binaries.

## Install (loose files)

Copy into `main/` of the game **or** `%APPDATA%\openmohaa\main\` (Roaming is loaded first):

```
ui/hud_score.urc
textures/hud/score_panel.tga
textures/hud/team_allies.tga
textures/hud/team_axis.tga
textures/hud/digit_0.tga … digit_9.tga
textures/hud/digit_empty.tga
```

If you already installed the health HUD, the `digit_*` files can be skipped (same textures).

URC changes need a **full game restart**. `vid_restart` does not reload this menu.

## cgame (live scores + clock)

Drop `src/cgame_score_hud.c` into OpenMoHAA `code/cgame/` and hook it:

`cg_local.h`

```c
void CG_ScoreHud_Init(void);
void CG_ScoreHud_Frame(void);
```

`cg_main.c` (end of `CG_Init`)

```c
CG_ScoreHud_Init();
```

`cg_drawtools.cpp` (start of `CG_Draw2D`)

```c
CG_ScoreHud_Frame();
```

Show this HUD in multiplayer instead of stock score / time widgets (`cg_servercmds.c`, map-load HUD setup):

```c
if (cgs.gametype) {
    cgi.Cmd_Execute(EXEC_NOW, "ui_addhud hud_score\n");
    cgi.Cmd_Execute(EXEC_NOW, "ui_removehud hud_timelimit\n");
    cgi.Cmd_Execute(EXEC_NOW, "ui_removehud hud_fraglimit\n");
} else {
    cgi.Cmd_Execute(EXEC_NOW, "ui_removehud hud_timelimit\n");
    cgi.Cmd_Execute(EXEC_NOW, "ui_removehud hud_fraglimit\n");
    cgi.Cmd_Execute(EXEC_NOW, "ui_removehud hud_score\n");
}
```

Build **x86** `cgame.dll`. Close the game before overwriting the DLL.

## fgame (team scores)

Stock stats put *your* team on the left, so Axis players saw a flipped board. In `player.cpp` `UpdateStats`, for team games:

```c
client->ps.stats[STAT_KILLS]         = dmManager.GetTeamAllies()->m_iKills;
client->ps.stats[STAT_HIGHEST_SCORE] = dmManager.GetTeamAxis()->m_iKills;
```

Build **x86** `game.dll` as well.

| Stat | Meaning on this HUD |
| --- | --- |
| `STAT_KILLS` (21) | Allies score |
| `STAT_HIGHEST_SCORE` (25) | Axis score |

## Layout (320×88, align right top)

| Element | rect |
| --- | --- |
| Panel | `4 4 312 80` |
| Allies icon | `10 8 46 46` |
| Allies digits | `58/71/84 18 13 26` |
| SCORE | `134 18 52 22` |
| Axis digits | `223/236/249 18 13 26` |
| Axis icon | `264 8 46 46` |
| ROUND TIME | `50 58 120 20` |
| Clock | `158 56 90 22` |
