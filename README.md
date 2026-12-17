# Games Autoindex

Python script that generates the HTML directory index for the game collection served at http://oracle.inetd.com/games/ — lists each game with its size and date.

If `thumbs/<GameName>.png` exists next to a game, the card uses that screenshot as its icon; otherwise it falls back to an emoji icon. The `thumbs/` folder and the generator itself are excluded from the listing.

## Run

```
python3 autoindex.python
```
