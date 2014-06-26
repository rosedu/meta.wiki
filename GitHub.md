# RFC organizare GitHub

### Motivație

* 165 membri
  * unii doar pentru că au participat la un proiect, nu sunt membri ai comunității, nu s-au implicat după
* 44 echipe
  * owners: 13 membri, ar trebui redusă la cei din aliasul github@rosedu.org (vezi [[Echipe | Echipe]])
  * echipă de ROSEdu members: aici ar trebui să fie toți
  * 2 echipe de CDL cu 10+ oameni
  * echipe separate pentru proiecte, multe din ele cu doar 2-3 membri
* 81 repos din care
  * 8 forks (2 de la proiecte externe, 6 de pe pagini personale, 1 -- Pidgin -- convertit)
  * 3 private (2 WoUSO based, 1 LPIC)

### Propuneri

1. 3 echipe principale:
  1. ROSEdu owners == alias github@rosedu.org
  2. ROSEdu members == membri ai _comunității_ (nu asociației) care s-au implicat în mai mult de un eveniment
  3. ROSEdu participants == participanți la un eveniment care nu s-au implicat mai târziu în alte proiecte (numele poate fi schimbat)
2. Echipe speciale pentru proiectele private: echipele care sunt acum
3. Drepturi echipe:
  1. ROSEdu owners: drepturi depline asupra organizației pe GitHub
  2. ROSEdu members: admin access to all repos
  3. ROSEdu participants: write access to event repos
  4. Echipe pentru proiecte: admin access
4. Verificat și oferit drepturi minimale pentru
  * creat repository-uri noi
  * șters repo-uri
  * modificat/adăugat colaboratori la proiecte
  * creare de branch-uri noi
  * modificat/adăugat hooks
5. Toate proiectele __publice__ (**RFC**: și cele private??) vor avea adăugat hook-ul de IRC
  * creează puțin zgomot pe IRC dar e mai bine decât discuții despre fitness/mâncare/politică/mâțe și ajută să vedem când avem activitate motivând astfel membrii noi să contribuie
  * în cazul unor modificări din rea-voință ne putem prinde rapid și rezolvăm problema
6. Fiecare responsabil pe proiect decide ce alte hook-uri și web services să adauge la proiectul lui
7. Toate proiectele vor avea un `README` (preferabil `README.md` pentru a beneficia de toate features oferite de GitHub Markdown) în care se va descrie proiectul iar dacă este un proiect creat pentru un eveniment (hackaton, CDL, OSSS, WebDev, etc.) va exista și o secțiune în care se vor lista evenimentele în care s-a contribuit la proiect

*NB*: punctele 3,4 se pot modifica dacă găsesc o diferență majoră între colaborator la proiect și team-member