## Cum adaug un repo?

1. [responsabil] Trimite mail la github@rosedu.org cu detalii repo (nume, descriere, privat/public, limbaj de bază)
    * dacă e privat: lista oamenilor care vor contribui la el
2. [github-team] Creează repo cu README.md și .gitignore inițial pe bază de limbaj
3. [github-team] Configurează hook IRC
4. [github-team] Adaugă echipa la repo
    * repo public: ROSEdu members
    * repo privat: echipă nouă, cu membrii din lista dată pe mail
5. [github-team] Mail de reply că a fost realizat repo-ul
5. [responsabil] Lucrează cu repo-ul

***

## Cum adaug un membru nou la un repo public?

1. [responsabil] Trimite mail la github@rosedu.org cu request
2. [github-team] Adaugă membru în echipa ROSEdu members
3. [github-team] Reply la mail

***

## Cum adaug un membru nou la un repo privat?

1. [responsabil] Trimite mail la github@rosedu.org cu request
2. [github-team] Adaugă membru în echipa corespunzătoare proiectului
3. [github-team] Reply la mail

***

## Cum procedez cu studenții la CDL/WebDev/OSOM/etc.

1. [responsabil] Trimite mail la github@rosedu.org cu lista de studenți
2. [github-team] Creează echipă temporară pentru event, adaugă lista primită în echipă
3. [github-team] Adaugă echipa la toate repository-urile atinse la eveniment

---

4. [github-team] La X zile (30-60) după terminarea evenimentului verifică activitatea membrilor din echipa temporară
    * dacă există activitate și în afara cursului, dacă persoana vrea să se implice: se mută în ROSEdu members
5. [github-team] Șterge echipa temporară

***

## Cum procedez în cazul unui hackathon?

1. [responsabil] Mail înainte de desfășurare
2. [github-team] Echipă temporară cu drepturi depline (inclusiv creat de repo-uri)
3. [responsabil] Creează echipe și repo-uri pe parcursul evenimentului (exact cum le-ar face echipa github în cazul unui request normal de repository)
4. [responsabil] Anunța când s-a terminat evenimentul
5. [github-team] Șterge echipele temporare

***

## Cum adaug un hook nou?

1. [responsabil] Mail pentru request cu detalii serviciu
2. [github-team] Adaugă hook
    * caz particular: hook-ul e dificil de configurat: adaugă în ROSEdu owners responsabilul pentru a putea configura manual hook-ul, șterge în 24 de ore

***

## Cum setez hook-ul de IRC?

1. [github-team] Proiect -> `Settings` -> `Webhooks & Services` -> `Add service` -> `IRC` (password required)
2. [github-team] server: `chat.freenode.net` sau `irc.freenode.net`
3. [github-team] port: `6667`
4. [github-team] room: `#rosedu-gh` (în cazul repo-urilor de Haskell și `, #haskell-ro` vă rog :+1: )
5. [github-team] check: `Long url`, `Notice` și `Active`
6. [github-team] Send test-payload (`Test service`)
7. [github-team] Verifică pe IRC trimiterea payloadului în 5-10 minute