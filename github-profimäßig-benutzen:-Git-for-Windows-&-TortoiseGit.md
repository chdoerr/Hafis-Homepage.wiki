1. Vernünftiger Texteditor: [Notepad++](https://notepad-plus-plus.org/download). Den mag git-for-windows besonders gern
2. (git for windows](https://gitforwindows.org) installieren
   - In diesem screen Notepad++ auswählen:
     ![git-for-win_install1](/i/wiki/git-for-win_install1.png)
3. SSH-Schlüssel erzeugen und mit github-Account verbinden (sh. https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent):
   - in der git-bash:
     * `ssh-keygen -t rsa -b 4096 -f ~/id2_rsa -C "your_name@your_computers_name"` (oder ...`"your_email@example.com"`)
     * `eval $(ssh-agent -s)`
4. [TortoiseGit](https://tortoisegit.org/download) installieren (bringt putty und pageant mit)