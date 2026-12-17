Put your own songs here (MP3) and the game plays them instead of the built-in tune:
  menu.mp3  - title screen / between levels
  play.mp3  - while you play
  boss.mp3  - during the boss fight
Then list them in tracks.json, e.g. { "menu": "music/menu.mp3", "play": "music/play.mp3", "boss": "music/boss.mp3" }
Any part set to null keeps the built-in music. Songs loop, so 1-2 minute tracks work best.
