1. Vernünftiger Texteditor: [Notepad++](https://notepad-plus-plus.org/download). Den mag git-for-windows besonders gern
2. (git for windows](https://gitforwindows.org) installieren
   - In diesem screen Notepad++ auswählen:
     ![git-for-win_install1](/i/wiki/git-for-win_install1.png)
3. SSH-Schlüssel erzeugen (sh. https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent):
   - in der git-bash:
     * `ssh-keygen -t rsa -b 4096 -f ~/.ssh/id2_rsa -C "your_name@your_computers_name"` (oder ...`"your_email@example.com"`) sh. [ssh-keygen manpage](http://man7.org/linux/man-pages/man1/ssh-keygen.1.html)
     * **unbedingt eine passphrase angeben!**
     * SSH-Agent starten: `eval $(ssh-agent -s)`
     * privaten Schlüssel dem SSH-Agenten bekanntmachen: `ssh-add ~/.ssh/id_rsa`
4. SSH-Schlüssel mit github-Account verbinden:
   * in (github.com](https://github.com) einloggen
   * Bei den [eigenen Einstellungen zu `SSH and GPG keys`](https://github.com/settings/keys) (<- oder einfach da klicken)
   * Klick auf `New SSH key`
4. [TortoiseGit](https://tortoisegit.org/download) installieren (bringt putty und pageant mit)