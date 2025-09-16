# Opis težave

Imamo Excel tabelo s podatki (ime, priimek, e-mail, datum rojstva …). Te podatke je potrebno samodejno vnesti v Word predlogo (npr. potrdilo, certifikat ali obrazec), nato pa:

**Ustvariti posamezne dokumente** – za vsako osebo posebej se generira Word dokument na podlagi predloge in vnesenih podatkov.

**Izvoziti v PDF**– vsaka kopija mora biti shranjena kot PDF datoteka, ki se poimenuje po imenu in priimku osebe.

**Poslati e-mail** – na e-naslov iz Excel tabele je treba poslati e-sporočilo, ki vsebuje ustrezen PDF kot priponko.

Gre torej za avtomatizacijo procesa množičnega ustvarjanja dokumentov, izvoza in pošiljanja e-pošte, pri čemer se podatki vzamejo iz Excel tabele in združijo z Word predlogo.

# Rešitev

**1. Priprava Excela**

V Excelu imej tabelo z glavo stolpcev: Ime, Priimek, Email, Datum rojstva, ipd.

Pomembno: prva vrstica naj bodo naslovi stolpcev (npr. “Ime”, “Priimek”, “Email”), ker jih bo Word uporabil kot polja.

**2. Priprava Word predloge**

Odpri Word in naloži predlogo potrdila.

Pojdi na Mailings (Pošiljanje) → Start Mail Merge (Začni spajanje) → Letters (Pisma).

Klikni Select Recipients (Izberi prejemnike) → Use an Existing List (Uporabi obstoječi seznam) → izberi svoj Excel.

Nato vstavi polja: Insert Merge Field → izberi npr. «Ime», «Priimek», «Datum rojstva» … kjer želiš, da se prikažejo v dokumentu.

**3. Priprava Modula**

Pojdi v Alt+F11 → Insert → Module.

Prilepi mojo kodo (shranjeno na GitHub).

Shranjeno makro poženeš z Alt+F8 → izberi makro → Run.

Makro nato avtomatsko:
✔️ generira posamezne dokumente,
✔️ izvozi PDF-je v mapo,
✔️ in jih pošlje na e-pošto iz Excela.
