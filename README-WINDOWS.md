# Quest Weaver Wiki – lokale Kopie (Windows)

Diese Kopie des [Quest Weaver GitHub-Wikis](https://github.com/undomick/godot_nexus_quest_weaver/wiki) liegt unter `C:\GitHub\godot_nexus_quest_weaver-wiki`.

## Windows-Einschränkung

Windows erlaubt keinen Doppelpunkt (`:`) in Dateinamen. Die ursprünglichen Dateien
`Quick-Start:-Your-First-Quest.md` usw. wurden deshalb umbenannt zu:

- `Quick-Start--Your-First-Quest.md` (Doppelstrich statt Doppelpunkt)
- `Quick-Start--Your-Second-Quest.md`
- `Quick-Start--Your-Third-Quest.md`

Die `_Sidebar.md` wurde angepasst, sodass die Links weiterhin funktionieren.

## Bearbeiten

Du kannst die Markdown-Dateien hier direkt bearbeiten. Änderungen werden lokal committet.

## Push zum GitHub-Wiki

Nach `git add`, `git commit` und `git push` landen die Änderungen im GitHub-Wiki.
Die Umbenennungen (Doppelpunkt → Doppelstrich) werden beim ersten Push dauerhaft übernommen; bestehende Lesezeichen/URLs auf die alten Namen funktionieren danach nicht mehr.

```powershell
cd C:\GitHub\godot_nexus_quest_weaver-wiki
git add .
git commit -m "Deine Änderungsnachricht"
git push origin master
```
