# tkinter-practice-apps

Small desktop GUI programs written in 2022 while learning Python and Tkinter.

## Contents

| Folder | What it is |
| --- | --- |
| `Calculator with Images` | Four-function calculator whose buttons are images |
| `Google Engine` | Search box that opens the top Google result in the browser (`googlesearch` package) |
| `Insta User Details` | Looks up an Instagram username and shows profile counts and details |
| `Notepad` | Text editor with new, open and save |
| `Restruant Management System` | Restaurant billing form: food and drink totals, tax and service charge, save the bill to a file, optional SMS of the bill (see `readme.txt`) |
| `Tic Tac Toe Game` | Two-player tic-tac-toe with win and draw detection |
| `calender` | Shows the calendar for a chosen month and year |

## Tech stack

Python 3, Tkinter, Pillow, `requests`, `googlesearch`.

## How to run

Install the extra packages, then run each script from inside its own folder, because the scripts load their icons and images by relative path:

```bash
pip install pillow requests google
cd "Tic Tac Toe Game"
python tic_tac_toe.py
```

## Notes and limitations

- These are beginner practice programs.
- `Insta User Details` calls Instagram's old `?__a=1` JSON endpoint, which Instagram no longer serves to anonymous clients, so it no longer works.
- The restaurant app's SMS feature uses the Fast2SMS API. The key is left empty in the code (`api = ""`), so sending is disabled until you add your own. Do not commit a real key.
- `iconbitmap` with `.ico` files works on Windows. On other platforms those calls may fail and can be removed.
