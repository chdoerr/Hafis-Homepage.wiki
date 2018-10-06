1. Vernünftigen Texteditor installieren: [Notepad++](https://notepad-plus-plus.org/download) (den mag git-for-windows besonders gern)
2. [git for windows](https://gitforwindows.org) installieren
   - In diesem screen Notepad++ auswählen:
     ![git-for-win_install1](/i/wiki/git-for-win_install1.png)
3. SSH-Schlüssel erzeugen (sh. https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent):
   - in der git-bash:
     * `ssh-keygen -t rsa -b 4096 -f ~/.ssh/id2_rsa -C "your_name@your_computers_name"` (oder ...`"your_email@example.com"`) sh. [ssh-keygen manpage](http://man7.org/linux/man-pages/man1/ssh-keygen.1.html)
     * **unbedingt eine passphrase angeben!**
     * SSH-Agent starten: `eval $(ssh-agent -s)`
     * privaten Schlüssel dem SSH-Agenten bekanntmachen: `ssh-add ~/.ssh/id_rsa`
4. SSH-Schlüssel mit github-Account verbinden:
   * in [github.com](https://github.com) einloggen
   * Bei den [eigenen Einstellungen: `SSH and GPG keys`](https://github.com/settings/keys) (<- oder einfach da klicken)
   * Klick auf `New SSH key`:
     ![add-SSH-key-to-github1](/i/wiki/add-SSH-key-to-github1.png)
   * Titel vergeben, den ***öffentlichen*** Schlüssel (`~/.ssh/id_rsa.pub`) einfügen und Klick auf `Add SSH key`
     ![add-SSH-key-to-github2](/i/wiki/add-SSH-key-to-github2.png)
   * Test: `git clone git@github.com:meisl/hafis.git hafis-test`
   * Test: `git push --all --progress "origin"`

5. [TortoiseGit](https://tortoisegit.org/download) installieren (bringt putty und pageant mit)
   * Am Ende des Setups `Run first start wizard` (default)
     - Im `Authentication and credential store`: Klick auf `Generate PuTTY key pair`
     - RSA **4096** bits
     - `Generate`
     - `Key comment`: z.B. `meisl@keiko` (Kurzname@Computername)
     - `Key passphrase`: schön lang, ruhig ein ganzer Satz.
     - `Save private key`: im `%HOME%` Verzeichnis neuer Ordner `.ssh`, darin `id_rsa.ppk` (`.ppk` **unbedingt** dazuschreiben)
     - *Öffentlichen* Schlüssel zum github-Account hinzufügen:
       * Text aus dem Feld `Public key for pasting into OpenSSH authorized_keys file:` kopieren (rechte Maustaste | `Alles kopieren`)
     - Empfohlen: `pageant` -> Autostart
       * in git-bash: `which pageant` -> `/c/Program Files/TortoiseGit/bin/pageant`
       * Verknüpfung davon erzeugen
       * In Eigenschaften der Verknüpfung | `Ziel`: ` %USERPROFILE%\.ssh\id_rsa.ppk` hinzufügen
       * Verknüpfung nach Autostart verschieben (Windows `Start`-Button | `Alle Programme` | `Autostart` | Rechtsklick: `Öffnen` oder `Öffnen - Alle Benutzer`
   * Schlüssel ins PPK-Format konvertieren:
     - `touch ~/.ssh/id_rsa.ppk` (später praktisch im Dateidialog)
     - `puttygen ~/.ssh/id_rsa` und passphrase eingeben
     - `Key comment` ändern auf "foo@bar"
     - `Save private key` als `id_rsa.ppk` (<- unbedingt `.ppk` mit dranschreiben)
     - `pageant`: `Add key`
     - Empfohlen: `pageant` -> Autostart
       