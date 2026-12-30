# Kako koristiti Upravitelj zgrada

Kratki vodič za svakodnevne poslove. Sva pravila o zaduženjima, uplatama i dugu opisana su u dokumentu
[Pravila i izmjene](https://kemalmuharemovic.github.io/upravitelj-zgrada-izdanja/pravila-i-izmjene.html).

Imena, adrese i iznosi na slikama su izmišljeni.

- [Instalacija i prva prijava](#instalacija-i-prva-prijava)
- [Zgrade i stanari](#zgrade-i-stanari)
- [Upis uplate](#upis-uplate)
- [Ko duguje](#ko-duguje)
- [Priznanice](#priznanice)
- [Troškovi i zaključivanje godine](#troškovi-i-zaključivanje-godine)
- [Rezervne kopije](#rezervne-kopije)
- [Nova verzija programa](#nova-verzija-programa)

## Instalacija i prva prijava

1. [Preuzmite program](https://github.com/KemalMuharemovic/upravitelj-zgrada-izdanja#readme) i pokrenite preuzetu datoteku.
2. Prijavite se korisničkim nalogom koji ste dobili. Za prijavu je potreban internet.
3. Pri prvom pokretanju upišite svoje podatke i podatke o kompaniji. Podaci o kompaniji ispisuju se na priznanicama.

## Zgrade i stanari

1. Otvorite **Zgrade** i kliknite **Dodaj zgradu**. Upišite naziv i adresu, pa kliknite **Sačuvaj i uvezi stanare**.
2. Kliknite **Odaberi Excel tabelu** ili **Odaberi Word priznanice**. Prije uvoza vidite šta će biti upisano, a vaše datoteke se ne mijenjaju.
3. Provjerite spisak i kliknite **Uvezi**.

Jednog stanara možete dodati i ručno: **Stanari → Dodaj stanara**.

![Stranica Zgrade](slike/zgrade.png)

Ako stanar odseli ili proda stan, ne brišite ga. Na njegovoj kartici kliknite **Izmijeni**, otvorite **Odjava stanara** i upišite zadnji mjesec.

## Upis uplate

1. Otvorite **Uplate** i odaberite zgradu i godinu.
2. Kliknite na neplaćen mjesec kod stanara.
3. Odaberite mjesece, ili kliknite **Odaberi sav dug**.
4. Provjerite iznos, datum i način plaćanja, pa kliknite **Sačuvaj uplatu**.

Ako upišete veći iznos od duga za odabrane mjesece, višak se plaća unaprijed za naredne mjesece.

![Stranica Uplate](slike/uplate.png)

![Prozor Nova uplata](slike/nova-uplata.png)

**Pogrešna uplata** se ne briše nego stornira: na kartici stanara, u **Historiji uplata**, kliknite **Storniraj** i potvrdite drugim klikom.

## Ko duguje

- **Pregled** pokazuje ukupan dug, broj dužnika i najveće dugove. Dugme **Uplati** uz dužnika otvara prozor za uplatu.
- Na stranicama **Uplate** i **Stanari** uključite **Samo dužnici**.
- Na stranici **Uplate** dugme **PDF za oglasnu ploču** pravi tabelu jedne zgrade za ispis, a **Izvezi u Excel** tabelu za dalju obradu.

![Stranica Pregled](slike/pregled.png)

## Priznanice

1. Otvorite **Priznanice** i odaberite godinu i zgradu.
2. Označite stanare. Kvačica u zaglavlju tabele označava sve prikazane.
3. Odaberite **Word** ili **PDF** i kliknite **Napravi**.

Iznos možete promijeniti u koloni **Mjesečno (KM)**. Dok je uključena kućica **Sačuvaj promijenjene iznose u kartice stanara**, novi iznos ostaje i u kartici stanara.

![Stranica Priznanice](slike/priznanice.png)

## Troškovi i zaključivanje godine

1. Otvorite **Zgrade** i kliknite na naziv zgrade.
2. Troškove i ostale prihode upišite dugmadima **Dodaj trošak** i **Dodaj prihod**.
3. Kad upišete sve uplate za prošlu godinu, odaberite tu godinu i kliknite **Zaključi**.

Godina se može zaključiti tek od 1. januara. Zaključena godina se ne mijenja, a neplaćeni mjeseci prelaze u **Raniji dugovi**.

## Rezervne kopije

Program pravi kopiju svaki dan pri pokretanju i pri zatvaranju ako je bilo izmjena. Preporučujemo da kopije čuvate i na vanjskom disku:

1. Priključite disk.
2. Otvorite **Postavke → Rezervne kopije**.
3. Kliknite **Odaberi folder na vanjskom disku**.

Na istom mjestu je i **Vrati podatke iz kopije**.

## Nova verzija programa

Ne morate ništa preuzimati. Program sam preuzme novu verziju i javi kad je spremna. Sačuvajte unos koji je u toku i kliknite **Restartuj i instaliraj**. Ako kliknete **Kasnije**, obavijest se vraća za 4 sata, a nova verzija se instalira i sama kad zatvorite program.
