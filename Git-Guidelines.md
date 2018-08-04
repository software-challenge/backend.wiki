Gute commit messages verfassen (bitte lesen und umsetzen!): https://chris.beams.io/posts/git-commit/

Für repository- und branch-Namen nur Buchstaben und Bindestriche verwenden, keine Unterstriche.

Wenn nicht gepusht werden kann, weil das lokale und remote repository divergiert sind, dann einfach `git pull --rebase` verwenden, das vermeidet hässliche merge commits.

Branches, die eingemergt wurden, direkt löschen, um Chaos zu vermeiden. Dafür kann vom Terminal folgendes command verwendet werden:
```
git push -d origin branchname
```

Wir haben uns dazu entschieden, auf feature-branches so chaotisch wie wir wollen zu mergen und committen, da diese dann per squash in master zurückgemerged werden. So bleibt am Ende alles übersichtlich.