# RetinaDraw – projektiohjeet

Selaimessa toimiva sovellus, jolla verkkokalvon pohjasta piirretään kaavakuva (esim. ablaatio ennen leikkausta). Kuva kopioidaan leikepöydän kautta PNG:nä Apotin (Epic) potilasmerkintään. Käyttäjä on vitreoretinaalikirurgi (HUS Silmäklinikka). Käyttöliittymän kieli on suomi.

## Periaatteet (älä riko näitä)

- **Yksi tiedosto:** koko sovellus on `index.html`, eli HTML, CSS ja JS samassa tiedostossa. Ei build-vaihetta, ei npm-riippuvuuksia eikä CDN-latauksia. Tiedoston pitää toimia suoraan avattuna (`file://`) ja intranet-palvelimelta.
- **Ei verkkoliikennettä eikä palvelinta:** potilastieto ei saa poistua koneelta. Mitään ei lähetetä minnekään.
- **Ei potilaan tunnisteita** kuvaan, tiedostonimiin eikä tallennettuihin malleihin. Piirroksia ei tallenneta automaattisesti. `localStorage` on käytössä vain käyttäjän omille malleille (`retinadraw.templates`), ja jokainen localStorage-kutsu on käärittävä try/catchiin.
- **Kohdeselaimet:** Edge/Chrome HUS:n Windows-työasemilla (ensisijainen), Safari macOS:ssä, iPad + Apple Pencil (pointer events, `touch-action:none`).
- **Vienti:** `navigator.clipboard.write` + `ClipboardItem('image/png')`. Varakeinona PNG-lataus. SVG muunnetaan canvasiin `XMLSerializer` + `Image` -reitillä, joten **kaikki SVG-tyylit tehdään attribuutteina, ei CSS-luokkina** (muuten ne katoavat viedystä kuvasta).

## Koordinaatisto ja konventiot

- SVG:n viewBox on `0 0 1000 1200`. Otsikkoalue on y 0–98, pohja on keskitetty pisteeseen (CX=500, CY=600) ja selite on y > 1098.
- **Mittakaava (v0.2):** atsimutaalinen ekvidistanttiprojektio foveasta, `MM = R_ORA/25` ≈ 15,8 yksikköä/mm verkkokalvon pintaa pitkin (silmä Ø 24 mm). Säteet: `R_ORA=396` (≈25 mm), `R_EQ=298` (≈18,8 mm), `R_PP=455` (pars planan etureuna ≈28,7 mm), `R_MAC=44` (makula 2,75 mm). Papilla 1,8 × 1,9 mm, keskipiste 4,4 mm nasaalisesti ja 0,4 mm foveaa ylempänä (`DISC_X`, `DISC_Y`).
- Verisuonet määritellään millimetreinä (`VESSELS_SUP`, peilataan alakaareksi) ja piirretään kapenevina täytettyinä polkuina (`taperD`): laskimo ≈0,15 mm papillalla, valtimo ≈0,7 × laskimo. Valtimo kulkee laskimon vieressä ja risteää sen kanssa (`wobble`).
- **Kulma `a`** = asteet myötäpäivään klo 12:sta (klo 3 = 90°). Apufunktiot: `pol(a,r)` → [x,y] ja `toPolar(x,y)` → {a,r}.
- **Näkymä edestä** (kuten pohjakuvassa): OD:llä papilla on oikealla (nasaalisesti), OS:llä vasemmalla. Kellotunnit ovat samat molemmille silmille. Valmismallit peilataan OS:lle (`mirA`), jotta "ylätemporaalinen" pysyy anatomisesti oikein.
- Leimojen paikallinen koordinaatisto: −y osoittaa kohti oraa. Sijoitettaessa `rot = a` (`autorot`), joten leima kääntyy automaattisesti. Käsin kääntäminen asettaa `autorot=false`.
- Perinteiset värit: punainen = kiinni oleva verkkokalvo ja verenvuoto, sininen = irtauma ja repeämien reunat, musta = pigmentti, vihreä = lasiaissamentumat, keltainen = eksudaatit, ruskea = suonikalvo. Repeämät piirretään punaisella täytöllä ja sinisellä reunalla.

## Tietomalli (`state.objects`)

| type | kentät | huom |
|---|---|---|
| `rd` | `pts[[x,y]]`, `total` | Ablaatio. Suljettu Catmull-Rom-käyrä, joka leikataan ora-ympyrään. Suonet muuttuvat sinisiksi `#rdClip`-clipPathin avulla. |
| `stamp` | `kind, x, y, rot, s, autorot, span?, w?, fl?` | Leimat: hevosenkenka, reika, operkuloitu, makulareika, verenvuoto, pigmentti, pvr, kryo, rajaus (laserrajaus, `span` 360/240) |
| `arc` | `kind, r, w, a1, a2` (a2>a1) | lattice, skiisi, jattirepeama, dialyysi, demarkaatio, laser, segmentti, cerclage (0–360) |
| `path` | `pts, color, width, closed` | Vapaa kynä tai täyttöalue |
| `text` | `x, y, tx?, ty?, text, color, size` | Kommentti, jossa valinnainen viiva kohteeseen |

Suunnitelmakerros (`PLAN`): cerclage, segmentti, laser ja kryo. Sen voi piilottaa.
`render()` piirtää koko SVG:n uudelleen merkkijonosta jokaisen muutoksen jälkeen. Kumoa/tee uudelleen perustuu JSON-tilannekuviin (`snapshot`/`restore`, enintään 150). Otsikkokentät eivät kuulu kumoa-historiaan.

## Toteutettu (v0.19)

- Papillaan ulottuvassa irtaumassa (`rdGeom1` mode `disc`) oranssi pallo ei enää ole takarajan kärki vaan istuu papillan reunalla kiinni olevan kiilan puolella (`g.H`). Siitä vetämällä asetetaan **yhdistymiskohta** `J`: kummut yhdistyvät papillan puolelta, ja kiinni oleva kiila päättyy kohtaan J (reunat E1→J ja J→E2, kumpikin kupera). Papilla itse piirtyy irtauman päälle.
- Tallennus: `param.jf` = J:n osuus kiilan keskilinjalla papillalta kohti oraa (`g.mline(u)`), joten J seuraa kiilaa, kun irtaumaa kierretään tai laajuutta muutetaan (ei peilausta tarvita). `param.jd = true` = käyttäjä veti kiilan papillaan asti. Ilman näitä irtauma ≥ `MERGE_SPAN` (300°, eli ≥ 10 h) saa oletuksena jf = 0,35–0,62.
- Pallon veto (`drag.disc`): kiinni olevalla alueella → J; papillan lähellä → kiila papillaan; irtauman sisään (kun J on papillalla) → takarajan syvyys kuten ennen. Jos J on jo asetettu, se ei liiku irtauman sisään ennen kuin osoitin tuodaan papillalle.
- Pikatyökalurivi (`positionFloat`) valitsee paikan, joka ei peitä näkyviä kahvoja (yläpuoli, alapuoli, sitten piirroksen sisällä useita paikkoja).

## Toteutettu (v0.18)

- Petrin palaute: papillasta makulaan lähtevät lyhyet suonet (`VTREE` 'M') poistettu.
- Otsikon tila on nyt **"Fovea irti/kiinni"** (fovea ratkaisee ennusteen). Se päätellään aina piirroksesta (`syncMacula`); ilman irtaumaa kenttä on tyhjä. Käsin asetettava Makula-kenttä ja Tamponaatti-kenttä poistettu Tiedot kuvaan -kortista. Irtauma-kortin kiinni/irti-kytkin poistettu (Petri): reunavedossa appi arvioi kellotunneista, ulottuuko takaraja foveaan (`estMacOff`: ≥6 h, tai 5 h temporaalinen meridiaani mukana), ja käyttäjä säätää kahvasta. Sisäinen kenttä on edelleen `header.macula`, `rdSel.macOff` asetetaan arviosta.
- Irtauma-kortin painikkeet: "Totaaliablaatio" ja "Piirrä vapaasti".
- Jättirepeämä: oletuksena oran lähellä (r = R_ORA−30, w 30), sirppimäinen, päät kapenevat, etureuna repaleinen (`raggedOff`, kulmaan sidottu siksak), takareuna käpertynyt paksu sininen.
- Oradialyysi (`dialyysi`): etureuna on piirroksen ora serrata (`oraR(a)`, jota myös `oraD` käyttää), takareuna sileä sininen kaari.
- Nimet: Pyöröreikä (`reika`), Subretinaalivuoto (`verenvuoto`), Oradialyysi.
- Uusi leima Lasiaisvuoto (`lasiaisvuoto`): vihreä ristikkoviivoitus soikiossa, leveyskahva `o.w`.
- Demarkaatioviiva piirretään vapaasti mustana viivana (työkalu `demark` → `path` jossa `kind:'demarkaatio'`; `kindOf` palauttaa kindin). Vanhat kaarimuotoiset demarkaatiot piirtyvät yhtenäisenä mustana viivana.
- Korjaus: papillaan ulottuvan yli 180°:n irtauman reuna kaartui koveraksi, koska "irtauman puoli" katsottiin irtauman keskeltä. Nyt kummankin reunan puoli katsotaan oralta reunan vierestä (`ref1`, `ref2`), ja kapeassa kiinni olevassa kaistaleessa kaarevuutta pienennetään, kunnes reunat eivät leikkaa toisiaan (`polyCross`).
- Totaaliablaatio on muokattava: reunavedossa ja oran kahvoissa (`pa1`/`pa2`, jatkuva kulma) alue voi kasvaa koko kehäksi (≥348° → `total`) ja pienentyä takaisin. Totaaliablaatiolla on `param` (sauma = `param.a1`) ja saumassa yksi kahva `pt`, jota sivulle vetämällä alue pienenee (`rdTotal`, `rdH`). Yhteenveto ja sijainti käyttävät `param`-kulmia.
- Leikkaussuunnitelma-kortti poistettu; plombit, laser ja kryo ovat Löydökset-kortissa ryhmänä "Leikkaus".

## Toteutettu (v0.17)

- Makulan tila päätellään piirroksesta (`syncMacula`, `maculaOff`): kun irtauma on piirretty, otsikon ja tekstiyhteenvedon "Makula irti/kiinni" seuraa sitä, onko fovea jonkin irtauman sisällä (tai totaaliablaatio). Aiemmin otsikko jäi lisäyshetken arvoon, vaikka takarajaa vedettiin foveen yli. Ilman irtaumaa makulakentän voi asettaa käsin.

## Toteutettu (v0.16)

- Piirteitä perinteisestä käsin piirretystä kaaviosta (Petrin esimerkkikuva): ora serratassa on kaarevat poukamat ja terävät hampaat kohti takanapaa (`oraD`). Sahalaita on selvä nasaalisesti (amplitudi 13) ja lähes sileä temporaalisesti.
- Kiinni oleva verkkokalvo on vaalean punertava (`ATTACHED` = #fbe9e3). Irtauman alue rajataan siitä pois maskilla `rdOutMask`, joten raja erottuu kuten punainen/sininen-konventiossa. Irtauman alla pohja pysyy #fffdfa:na, jotta läpän `RD_TINT` täsmää.
- Esimerkin sinisiä poimuviivoja ja selitetekstejä ei lisätty: poimut todettiin aiemmin sekaviksi (v0.7), ja selitteet tulevat jo alalaidan symboleista.

## Toteutettu (v0.15)

- Repeämien muoto on säädettävissä. Hevosenkenkä: leveys `o.w` ja läpän pituus `o.fl` sinisistä pyöreistä kahvoista (`tw`, `tl`), 0,35–3 ×. Reikä ja operkuloitu: leveys `o.w` (soikio). Kahvat lasketaan leiman paikallisista koordinaateista (`loc`). Laserrajaus kasvaa repeämän mukana.
- Hevosenkengän läppä on irtauman sävyä (`RD_TINT` = #dde5f5) ilman reunaviivaa, joten tyvi sulautuu ympäröivään irtaumaan. Vain aukon sisäreuna (läpän vapaa reuna) on tummansininen.
- Kahvat skaalautuvat näytön mukaan (`touchHandles`): kosketuslaitteella (`COARSE`) kahva on noin 11 px säde ja jokaisen alla on näkymätön ~48 px osuma-alue. Hiirellä osuma-alue on ~26 px.

## Toteutettu (v0.14)

- Keltainen Lincoff-avustin ("Repeämä?"-alue ja kortin teksti) poistettu Petrin pyynnöstä. "Irtauma tästä" (`rdFromBreak`) on edelleen käytössä.
- Papillaan ulottuvan irtauman reunat (ora → papilla ja papilla → ora) kaartuvat aina vähintään `BOW_MIN` = 0,09 × jänne irtaumasta poispäin. Aiemmin "makula kiinni" -sovitus suoristi ne esim. klo 3–9, 7–1 ja 8–2. Jos fovea jää silti rajan sisään, tekstiyhteenveto noudattaa käyttäjän valintaa (`param.d`).

## Toteutettu (v0.13)

- Tekstiyhteenveto on tiivis: saman lajin löydökset ovat yhdellä rivillä ja kellotunnit mainitaan kerran kukin kehän järjestyksessä, esim. "Hevosenkenkärepeämät klo 11 ja 1." Kaarien välit yhdistetään ("Lattice klo 10–12"). Sijaintivyöhyke (ekvaattori/ora) jätetään pois (`buildSummary`, `hourOrder`, `rangesFi`, `PLURAL`).
- Kellotaulupaneeli poistettu. Irtauma vedetään suoraan piirroksen kellotuntikehää pitkin, eli oran ulkopuolisessa renkaassa (`inRing`, `drag.mode='rdsweep'`, `sweepMove`). Veto napsahtaa kokonaisiin tunteihin ja näkyy heti. Kortissa ovat Makula kiinni/irti, Koko kehä ja Vapaa raja.
- (Poistettu v0.14) Lincoffin säännöt (`lincoff`): jos irtaumassa ei ole repeämää, piirroksessa näkyy oranssi katkoviivainen "Repeämä?"-alue (vain editorissa, ei viennissä) ja kortissa teksti. Säännöt: 1 = 1,5 h ylärajasta (98 %), 2 = klo 11–1 kolmio (93 %), 3 = alaosassa korkeamman reunan puolella, tasaisessa klo 6 (95 %). Vihjeen voi kytkeä pois ⋯-valikosta (`view.lincoff`).
- Nesteen kulku: repeämän pikatyökalurivillä on "Irtauma tästä" (`rdFromBreak`). Se luo irtauman, joka leviää repeämästä alas samalla puolella, ja repeämä jää 1,5 h ylärajan alle. Kun irtauma luodaan repeämän kohdalle, takarajan kärki siirtyy kohti repeämää (`skewToBreaks`).
- Laserrajaus (`stamp` kind `rajaus`, `span` 360/240): kaksi lomittaista laserpisterengasta. Lisätään repeämän pikatyökaluriviltä tai Leikkaussuunnitelma-paneelista klikkaamalla repeämää (`placeStamp` napsahtaa lähimpään repeämään). Osittaisen rajauksen aukko on kohti oraa, ja sitä käännetään kääntökahvasta. Rajaus liikkuu repeämän mukana. Se ei kuulu suunnitelmakerrokseen.
- Tunnettu rajoite: yli noin 5 tunnin irtauma ei pysy "makula kiinni" -tilassa, koska kupera takaraja kulkee foveen yli. "Irtauma tästä" pitää tämän takia irtauman enintään noin 4,7 tunnissa.

## Toteutettu (v0.12)

- Käyttöliittymä yksinkertaistettu työnkuluksi: vasemmalla numeroidut vaiheet **1 Irtauma → 2 Löydökset** (v0.18 alkaen leikkaus on Löydösten ryhmänä), ylhäällä Kopioi kuva. Repeämät ja kehän muutokset ovat samassa Löydökset-kortissa (ryhmät Repeämät / Muut, `TEARS`, `OTHERS`).
- Piirtotyökalut (Valitse, Kynä, Alue, Teksti, Kumi) ovat vaakapalkkina piirroksen yläpuolella (`#drawBar`). Väripaletti näkyy vain kynällä, alueella, tekstillä tai valitulla vedolla/tekstillä (`updatePalette`).
- Kellotaulu on suora käsittely: veto lisää irtauman, kun sormi nostetaan, eikä Lisää-painiketta enää ole. Valitun irtauman laajuus ja makula kiinni/irti päivittyvät heti (`dialApply`, `dialTarget`). Ennen lisäystä esikatselu on katkoviivalla. "+ Uusi alue" poistaa valinnan.
- Valittu kohde -kortti poistettu. Vihjepalkki (`updateHint`) näyttää valitun kohteen nimen, sijainnin ja ohjeen, muuten aktiivisen työkalun ohjeen tai aloitusohjeen. Näytä-kytkimet ovat ⋯-valikossa.
- Leimat piirretty uudelleen yhtenäiseen tasaiseen tyyliin: hevosenkenkä pyöristetyin sakaroin ja läpällä, operkuloitu reikä soikealla operkulumilla, PVR tasaisena tähtenä ilman korostuksia, laser ja kryo tasaisina pisteinä. Leimojen oletuskoko on 1,5.
- Vorteksilaskimot ovat pelkkä symbolinen apuviiva: ohut soikea ääriviiva ja neljä hiusviivaa, väri `#d1d1d6`, ei täyttöä.
- Puhelinleveydellä yläpalkki tiivistyy (ei logoa, ei tee uudelleen -painiketta).
- Tekstiyhteenveto ei enää käytä sanaa "bulloottinen", koska realistinen näkymä ei ole käytössä.

## Toteutettu (v0.11)

- Vorteksilaskimot taustan apuviivoina (`vortexMarkup`): sukkulamainen ampulla ≈1,8 × 0,8 mm noin 1,7 mm ekvaattorin takana vinoissa kvadranteissa, 7 ohutta kaartuvaa haaraa viuhkana takaa ja sivuilta, vaalea läpikuultava väri.
- Kellotaulun pikkukuva piirtää saman muodon kuin piirros (`rdGeom`, kupera raja, papilla kiinni).
- Makulareikä-ruudun klikkaus lisää leiman suoraan foveaan (raahaus paneelista toimii edelleen).

## Toteutettu (v0.10)

- "Kaavio | Realistinen" -kytkin poistettu käyttöliittymästä (idea ei toiminut käytössä). Realistisen näkymän koodi (`view.real`) on vielä tallella, mutta se ei ole käytössä.
- Irtauma ulottuu lähemmäs papillan reunaa (`DISC_WRAP` = 1,12 × papillan säde).
- Kaarien neliökahvaa voi siirtää myös sivusuunnassa: `param.t1`/`t2` (0,15–0,85) määrää kaaren huipun kohdan jänteellä, `b1`/`b2` kaarevuuden.

## Toteutettu (v0.9)

- Takaraja kaartuu aina irtaumasta poispäin (kupera): kärki pakotetaan jänteen taakse vähintään 0,12 × jänteen pituus (`rdGeom1`, `awayNormal`).
- Kun irtauma ulottuu papillaan, papilla jää kiinni ja reunoja on kaksi: ora → papilla ja papilla → ora. Kumpikin on oma kupera kaarensa (`arc3`, `bowPt`), joita papillan reuna yhdistää irtauman puolelta. Kaarevuutta säädetään omilla kahvoillaan (`pb1`, `pb2` → `param.b1`, `param.b2`).
- Makula kiinni: jos fovea jäisi irtauman sisään, kaaria ja takarajaa madalletaan automaattisesti (`rdGeom`). Makula irti: kaaria kasvatetaan foveen ohi, jos se onnistuu luontevasti.

## Toteutettu (v0.8)

- Ablaatio on parametrinen (`o.param = {a1, a2, am, d}`): oran meridiaanit a1–a2 ja takarajan kärki (kulma `am`, syvyys `d` oralta; `d > R_ORA` = makula irti). Takaraja on ympyränkaari oran pisteiden ja kärjen kautta (`rdParamPts`, `circum`), joten se kaartuu tasaisesti. Oletussyvyys jänteen mukaan (`rdDefaultDepth`). `pts` lasketaan parametreista jokaisessa renderöinnissä (`rdFromParam`).
- Kahvat: kaksi oran kahvaa (`pa1`, `pa2`) ja takarajan kärki (`pap`, vedä syvemmälle/matalammaksi ja sivuttain). Kohteen raahaus kiertää ablaatiota foveen ympäri. Pikatyökalurivin "Hienosäädä muotoa" muuttaa rajan harvoiksi vapaiksi pisteiksi (`fineVerts`).
- Papilla ei irtoa: jos raja osuu papillan kohdalle, se kiertää papillan irtauman puolelta (`discWrap`).

## Toteutettu (v0.7)

- Näkymäkytkin yläpalkissa "Kaavio | Realistinen" (`view.real`, oletus Kaavio, ei tallennu). Kaavio on perinteinen piirros: tasainen ablaatio, plombit läpikuultavina nauhoina irtauman päällä, ei suonten taipumista eikä pullistusta. Realistinen näyttää v0.6:n pussit, harjanteet ja pullistuksen. Vienti noudattaa valittua näkymää. "Bulloottinen"-kytkin näkyy vain realistisessa näkymässä (`isBull(o)` = `view.real && o.bull`).
- Pussin korkeus nesteen kulkeutumisen mukaan (`fluidHeight`, Lincoff): yläosan irtauma ja yläosan repeämä → syvät lohkot, alaosan repeämä tai alaosan irtauma → matala. Repeämän meridiaanilla pussi on korkein. Repeämät haetaan irtauman sisältä (`breaksIn`: hevosenkenkä, reikä, operkuloitu, jättirepeämä, dialyysi).

## Toteutettu (v0.6)

- Bulloottinen ablaatio laajakulmakuvien mukaan (`bullGeom`, `bullLobes`): takaraja roikkuu 1–4 kuperana lohkona kohti takanapaa (pituus kaarta pitkin / 230), lohkojen väliin jää laaksopoimu, joka kulkee pussin sisään ja kaartuu kohti oraa. Reunan sisäpuolella kirkas heijaste (`filter#glow`), reunan alla varjo, maitomainen läpikuultamaton verkkokalvo. Lohkottu polku on `rdPathD`:n palauttama, joten täyttö, clipit ja maskit seuraavat sitä. Pussin suonet taipuvat lohkojen mukana (`bullWarp`, vaimennettu papillan kohdalla), ja kiinni olevan verkkokalvon suonet peitetään pussin alta (`#bullMask`).
- Plombit oletuksena leveämpiä (`ARC_W`: cerclage 40, segmentti 80, radiaalinen 70 × 170). Pikatyökalurivillä suuntavalinta "Sirkulaarinen | Radiaalinen".
- Harjanteella voimakkaampi kontrasti, valkoinen harjaviiva ja varjo takareunassa. Indentaation suurennos `BULGE` (`buckleBulge`): leimat harjanteen päällä venyvät poikkisuunnassa (1 + k·cos πu) ja hieman pituussuunnassa (paikka ja kahvat pysyvät ennallaan). Kynän vedot ja alueet taipuvat samoin kuin suonet (`bulgePts` → `WARP`).
- Subretinaalijuoste poistettu paletista (piirretään käsin); vanhat mallit renderöityvät edelleen.

## Toteutettu (v0.5)

- Plombit: leveys enintään 220 (kahva myös cerclagessa), radiaalinen plombi (`o.radial`, `o.len`; työkalu "Radiaalinen" tai pikatyökalurivin kytkin `toggleRadial`). Radiaalisessa a1/a2 = keskikulma ± 0,5°.
- Suonet pullistuvat harjanteen yli kaarena, voimakkuus `6 + 0,4 × leveys` (`buckleWarp`). Perifeeriset suonihaarat jatkuvat lähes oraan asti.
- Yläosan ablaatio on oletuksena bulloottinen (`isSuperior`). Pussittuminen: kupumainen liukuväri (`dome_<id>`), varjo takarajan ulkopuolelle ja kaartuvat poimut kohti oraa (`rdCreases`).

## Toteutettu (v0.4)

- Ablaatioita voi olla useita (`putRD`). Päällekkäiset alueet yhdistyvät piirroksessa: yhteinen täyttö ja ääriviiva, jonka sisäosat peitetään maskilla `rdOutMask`. Kokonaan jo merkityn alueen sisään ei lisätä uutta. Valittu ablaatio päivitetään kellotaululla, "+ Lisää uusi alue" lisää uuden.
- Bulloottinen ablaatio (`o.bull`, pikatyökalurivin kytkin): takarajan sisäpuolinen pehmeä varjo (`filter#soft`), aaltoilevat poimut (`rdFolds`, korostus + varjo) ja koholla olevien suonten varjo (`filter#lift`). Viety PNG säilyttää efektit.
- Uudet/realistisemmat leimat: PVR-tähtipoimu (`PVR_SVG`), subretinaalijuoste (`juoste`, `JUOSTE_SVG`), kryoarpi pigmentteineen, laserarvet.
- Plombit muokkaavat pohjaa: cerclage ja segmentti piirretään harjanteena (säteittäinen liukuväri `bg_<id>`, tummat reunaviivat) suonten alle, ja suonet taipuvat harjanteen kohdalla (`buckleWarp` → `WARP`).

## Toteutettu (v0.3)

- Verisuonipuu `VTREE` (laskimot ja valtimot omina puinaan, haarat kiinnittyvät emoon), pehmeä mutkittelu `meanderMM` siemenellisellä satunnaisluvulla `rng` – piirros on joka kerta sama. Alakaari peilataan papillan vaakatason suhteen.
- Papillan kuoppa ISNT-säännön mukaan (`discMarkup`), vorteksilaskimoiden ampullat ≈1,5 × 1 mm haaroineen.
- Valittu ablaatio synkronoi kellotaulun.
- Hevosenkenkärepeämä uusittu (U-reuna kärki taaksepäin, läppä kohti oraa). Leimojen viivat ohenevat suhteessa kokoon.
- Koon säätö: kulmakahva ja kääntökahva leimoissa, leveyskahva kaarissa, pikatyökalurivi (`#floatbar`) valitun kohteen yllä, +/− ja R -näppäimet, ⌘/Ctrl+D monistaa, nipistys/Ctrl+rulla. Viimeisin leimakoko muistetaan lajeittain (`lastSize`).
- Leimat voi raahata paneelista suoraan piirrokseen. Lisäyksen jälkeen työkalu palaa valintaan ja uusi kohde on valittuna.

## Toteutettu (v0.2)

- Anatomisesti johdonmukainen mittakaava (ks. yllä), ohuemmat ja kapenevat verisuonet, kolmas kehä (pars plana) kuten perinteisessä piirroskaaviossa, nasaalisesti hammastettu ora, vorteksilaskimot maamerkkeinä (kytkettävissä).
- Applen tyylinen käyttöliittymä: kuvakeruudukot, kontekstuaalinen vihjepalkki piirroksen alla, ablaation kellotaulu (vedä tunneista), mallivalikko pienoiskuvineen, ⋯-valikko (PNG, teksti, kuvan leveys, oma malli, tyhjennys).
- `prompt()`/`confirm()` korvattu omalla dialogilla `ask()`. Pikanäppäimet V, P, A, E, T työkaluille.
- **Huom:** SVG-attribuutteihin ei saa tulla lainausmerkkejä (esim. `FONT`-vakiossa vain yksinkertaiset lainausmerkit), muuten vienti rikkoutuu.

## Toteutettu (v0.1, prototyyppi)

OD/OS (peilaus kysytään), kehät, ora serrata, kellotunnit, papilla, suonirungot, ablaatiotyökalu (kellotunnit + makula kiinni/irti) ja vapaa ablaation raja, muokattavat rajapisteet, 7 löydösleimaa, 5 kaarityökalua, suunnitelmakerros, kynä, täyttöalue, kumi, kommentit nuolella, paletti konventioselitteineen, otsikkokentät (makula, PVR, linssi, tamponaatti), automaattinen selite, tekstiyhteenveto, 8 valmismallia ja omat mallit, kumoa/tee uudelleen, kuvan kopiointi leikepöydälle, PNG-lataus. Pikanäppäimet: Ctrl/Cmd+Z, Ctrl/Cmd+Shift+Z, Delete, Esc ja Ctrl/Cmd+C (kopioi kuvan, jos tekstiä ei ole valittuna).

## Kehitysjono (ehdotukset, prioriteettijärjestys avoin)

1. **Testaa Apotissa:** liittyykö kuva merkintäeditoriin Ctrl+V:llä HUS:n Edgessä? Jos ei, selvitä varareitti (media-liite tai muu).
2. Indirektin oftalmoskopian käänteinen näkymä kytkimenä (piirros käännetään 180°, tekstit pysyvät pystyssä).
3. ~~Lincoffin säännöt~~ (v0.13).
4. Lisää leimoja: snail track, choroidean irtauma, lasiaisverenvuoto, tamponaattikupla.
5. Moninkertainen valinta, kopioi/liitä objekteja, objektin monistus.
6. Kosketuskäytön hionta iPadilla (isommat kahvat, kahden sormen zoom?).
7. Kommenteille monirivinen teksti.
8. Intranet-julkaisu (HTTPS-osoite parantaa leikepöydän toimivuutta).

## Työtapa

- Repo: github.com/aaltonenpetri/retinadraw (yksityinen).
- Testaa muutokset avaamalla `index.html` selaimessa. Tarkista selaimen konsoli ja varmista, että viety PNG näyttää samalta kuin ruudun piirros.
- Pidä koodi yhdessä tiedostossa ja jäsenneltynä (`/* ---------- osio ---------- */`). Jos tiedosto kasvaa hankalaksi, ehdota käyttäjälle jakoa ennen kuin teet sen. Jako vaatisi yksinkertaisen build-skriptin, joka kokoaa lopuksi yhden HTML-tiedoston.
- Viestit ja käyttöliittymätekstit ovat suomeksi.
