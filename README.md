# Noteappwa
Start Claude Notes.bat now finds Python on any PC. Before, it pointed at the exact Python location on this laptop. It also skips the fake "python" entry that Windows adds for the Microsoft Store.
Sign in Claude (one time).bat is gone, because the setup handles sign-in. If you're ever signed out, run the setup again.
Finding Claude Code: the app now finds it wherever it's installed: official installer, npm, or the desktop app. It also picks up the newest copy after an update. The desktop app already updated it once today, and the app found the new version on its own.
Mac or Linux: I also added setup.sh and start.sh for a Mac or Linux laptop, but I couldn't test those here.
Rebuilding the zip: after future changes, run python tools/make_package.py to rebuild it.
