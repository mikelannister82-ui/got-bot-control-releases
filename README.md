# got-bot-control-releases
## Phone Check for testers

Update GoT Bot Control, then run this once in Termux on the controller while the control server is running and crafting is stopped:

``sh
curl -fsSL https://raw.githubusercontent.com/mikelannister82-ui/got-bot-control-releases/main/phonecheck/install.py -o "$HOME/install-phonecheck.py" && python3 "$HOME/install-phonecheck.py"
``

Then open **Phone Check (testers)** in the app.
