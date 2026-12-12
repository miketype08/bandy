# Bandytavlan på iPad, utan nätverk

Du gör tre saker en gång. Därefter fungerar appen på iPaden även i flygplansläge.

## Del 1 – Lägg upp appen på GitHub (från en dator, cirka 10 minuter)

1. Packa upp `bandytavlan-ipad.zip` på datorn.
2. Gå till **github.com** och skapa ett konto med **Sign up**. Användarnamnet syns i adressen, till exempel `mikael-bandy`.
3. Tryck på **+** uppe till höger och välj **New repository**.
   - **Repository name:** `bandytavlan`
   - Välj **Public**. Gratisversionen av GitHub Pages kräver det.
   - Tryck **Create repository**.
4. På sidan som visas, tryck på länken **uploading an existing file**.
5. Öppna den uppackade mappen `bandytavlan-ipad`. Markera **allt innehåll**, alltså `index.html`, `sw.js`, `manifest.webmanifest`, `LÄS-MIG.md` och mapparna `icons` och `fonts`, och dra in det i webbläsarfönstret.
   - Dra innehållet, inte själva mappen. Annars hamnar allt en nivå för djupt.
   - **Lägg inte** `bandytavlan-trupp.txt` här, eftersom allt på GitHub är publikt.
6. Tryck **Commit changes**.
7. Gå till **Settings** och sedan **Pages** i menyn till vänster.
   - Under **Build and deployment** väljer du **Source: Deploy from a branch**.
   - Under **Branch** väljer du `main` och `/ (root)` och trycker **Save**.
8. Vänta 1–2 minuter och ladda om sidan. Överst står då **Your site is live at**:
   `https://DITT-ANVÄNDARNAMN.github.io/bandytavlan/`
   Det är appens adress. Öppna den på datorn för att kontrollera att tavlan syns.

## Del 2 – Installera på iPaden (med internet, en gång)

1. Öppna adressen i **Safari**. Det måste vara Safari.
2. Tryck **Dela**, alltså fyrkanten med en pil uppåt, och välj **Lägg till på hemskärmen** och sedan **Lägg till**.
3. Öppna **Bandytavlan från ikonen på hemskärmen**. Vänta några sekunder medan appen sparas på iPaden.
4. Stäng appen och slå på **flygplansläge**. Öppna appen igen från ikonen. Den ska starta och fungera som vanligt.

Använd alltid ikonen på hemskärmen, inte Safari. Appen har sitt eget minne, och truppen finns bara där.

## Del 3 – Lägg in truppen (en gång)

1. Lägg `bandytavlan-trupp.txt` i Dropbox, eller mejla den till dig själv.
2. Öppna filen på iPaden, markera all text och kopiera.
3. Öppna **Bandytavlan från hemskärmen**. Gå till **Trupp → Klistra in en lista**, klistra in texten och tryck **Lägg in i truppen**.
   Nu finns 35 spelare i truppen. Gustaf Karlsson och Rasmus Flodh är markerade som målvakter (MV).

## Inför träning eller match

1. Under **Trupp**, bocka i vilka som är **med idag**. **Ingen** avmarkerar alla.
2. Tryck **Ställ upp på planen**.
   - En målvakt ställs i mål.
   - Övriga fyller utespelarplatserna.
   - Resten hamnar på bänken. Det får plats högst 10 avbytare.
3. Ändra fritt därifrån. Dra spelarna, byt med avbytare, eller tryck på en spelare och välj **Från truppen**.

Nummer och position kan sättas på varje spelare under **Trupp → Ändra** när de bestäms.

## Ändra truppen längre fram

- **En spelare:** Trupp → Ändra eller Ta bort.
- **Hela listan:** klistra in den nya listan och bocka i **Ersätt nuvarande trupp**. Spelare som redan finns får uppdaterat nummer och position.

## Säkerhetskopia

Allt sparas bara på iPaden. Gör så här ibland:

1. Gå till **Flytta till en annan enhet → Kopiera all data**.
2. Klistra in texten i en anteckning eller i Dropbox.

Om appen tas bort från hemskärmen försvinner också det som är sparat i den. Med kopian och **Läs in** får du tillbaka allt.

## Uppdatera appen

Ladda upp den nya `index.html` till samma repo på GitHub. Gå in på repot, välj **Add file → Upload files** och tryck **Commit changes**. iPaden hämtar den nya versionen nästa gång appen öppnas med internet, och den syns gången därefter. Truppen ligger kvar.
