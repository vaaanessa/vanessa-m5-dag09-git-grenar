# Git-logg

Klistra in utskrifter och svara på frågorna. Det här är din dokumentation av dagens arbete.

## 1. Utgångsläget

Skriv ut `git log --oneline --graph --all` direkt efter att du klonat. Klistra in här:

```
* 5a5841d (HEAD -> main, origin/main, origin/HEAD) Modul 5 i TypeScript med Vite
* 3804533 Add files via upload
* f7a13a4 Add files via upload
* c9a0075 Initial commit
```

## 2. Merge utan konflikt

Klistra in `git log --oneline --graph --all` efter merge:

```

*   2cb2710 (HEAD -> main) Merge branch 'meny-nyheter'
|\
| * bb9b89a (meny-nyheter) Lägg till kanelbulle på menyn
* | 14a3e9b Lägg till telefonnummer
|/
* b1560fc Document initial Git history
* 5a5841d (origin/main, origin/HEAD) Modul 5 i TypeScript med Vite
* 3804533 Add files via upload
* f7a13a4 Add files via upload
* c9a0075 Initial commit
```

Fråga: Vad är skillnaden mellan en _fast-forward_-merge och en merge som skapar en egen merge-commit? Svara med egna ord:

En fast-forward-merge sker när main inte har fått några egna nya commits sedan grenen skapades. Då kan Git flytta fram main till den andra grenens senaste commit.

En merge med en egen merge-commit sammanför två grenar som båda har fått nya commits. Så blev det i min övning, eftersom jag lade till telefonnumret på main och kanelbullen på meny-nyheter. Git skapade en ny commit som förenade ändringarna.

## 3. Konflikten

Klistra in filen med konfliktmarkörerna, precis som den såg ut innan du löste den:

```
# Öppettider

Vardagar: 07–18
<<<<<<< HEAD
Helger: 10–17
=======
Helger: 09–18
>>>>>>> oppettider-sommar
Röda dagar: stängt
```

Fråga: Vad betyder `<<<<<<< HEAD`, `=======` och `>>>>>>> grennamn`?

`<<<<<<< HEAD` börjar versionen från grenen jag står på.

`=======` skiljer de två versionerna åt.

`>>>>>>> oppettider-sommar` avslutar versionen från grenen jag försöker slå ihop.

Hur löste du den, och varför blev det så?

Jag valde Helger: 10–18, med öppningstiden från helggrenen och stängningstiden från sommargrenen. Sedan tog jag bort konfliktmarkörerna. Konflikten uppstod eftersom båda grenarna hade ändrat samma rad till olika öppettider.

## 4. Ångra

Vad är skillnaden mellan `git restore`, `git revert` och `git reset`? Vilken är säkrast när ändringen redan är pushad?

git restore ångrar ändringar i en fil som du ännu inte har lagt i staging.

git revert skapar en ny commit som ångrar en tidigare commit. Historiken finns kvar.

git reset kan flytta grenen tillbaka till en tidigare commit.

git revert är säkrast när ändringen redan är pushad, eftersom det bevarar historiken som andra kan ha hämtat.

### Varför ska .env inte committas?

En .env-fil kan innehålla lösenord och API-nycklar. Om filen committas och pushas kan andra få tillgång till dem. Uppgifterna kan också finnas kvar i Git-historiken även om filen tas bort.

## 5. Pull request

Länk till din pull request (på ditt eget repo):
https://github.com/vaaanessa/vanessa-m5-dag09-git-grenar/pull/1

## 6. Reflektion

Vad är det värsta som kan hända om man kör `git push --force` på en gren som andra använder?

Den tvingar upp min version till GitHub och kan skriva över andras commits, så att deras arbete försvinner från den gemensamma grenen.
