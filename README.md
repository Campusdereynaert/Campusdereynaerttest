# Website GO! Campus de Reynaert

Alle teksten, foto's, links en video's staan in de map `content/`. Je past ze aan met Pages CMS, zonder in de code te werken.

## Eerste keer online zetten
1. Maak een gratis account op github.com en maak een nieuwe repository (bijvoorbeeld `campusdereynaert`).
2. Zet alle bestanden uit deze map in de repository (knop "Add file" > "Upload files"): `index.html`, de mappen `content`, `images` en `videos`, en de bestanden `.pages.yml` en `.nojekyll`. Op Mac zie je bestanden die met een punt beginnen met Cmd+Shift+. in de Finder.
3. Ga in de repository naar Settings > Pages. Kies bij "Source" voor "Deploy from a branch", kies de branch `main` en de map `/ (root)`. Na een paar minuten staat de site online.
4. Een eigen adres (www.campusdereynaert.be) stel je in bij Settings > Pages > Custom domain. De beheerder van het domein moet de DNS-instelling aanpassen. GitHub toont welke gegevens daarvoor nodig zijn.

## Aanpassen met Pages CMS
1. Ga naar pagescms.org en log in met GitHub.
2. Kies je repository. Links staat per pagina een lijst, bijvoorbeeld "Park Uniek: Onze toolbox".
3. Pas een veld aan en kies Opslaan. De site is na een paar minuten bijgewerkt.

## Foto's en video's
- Foto's upload je in het CMS bij een afbeeldingsveld (komen in de map `images/`).
- De plaatsen waar nu "Foto of video volgt" staat, vul je in bij "Foto's en video's". Kies wat je wilt tonen: een foto, een video via link (YouTube, Vimeo of mp4) of een video die je zelf uploadt (map `videos/`).
- Gebruik voor video bij voorkeur een YouTube- of Vimeo-link. Bestanden groter dan 100 MB nemen GitHub niet aan.

## SaltoNieuws (pdf)
1. Kies in Pages CMS "Salto Humano: SaltoNieuws (pdf)".
2. Voeg een editie toe met titel en datum en upload de pdf.
3. Kies Opslaan. De nieuwste editie staat bovenaan op de pagina Nieuws.

De afbeelding van de voorpagina wordt automatisch gemaakt door `.github/workflows/voorpaginas.yml` (map `documenten/voorpagina/`). Vervang je een pdf met dezelfde naam, verwijder dan ook die afbeelding.

De pdf staat openbaar online.

## Wat staat waar
- `content/<pagina>.json`: de teksten, per pagina en per onderdeel van de pagina.
- `content/instellingen.json`: links naar sociale media en Smartschool, en de titel die in het tabblad van de browser staat.
- `content/studieaanbod-richtingen.json`: de lijst met richtingen.
- `content/media.json`: de foto- en videoplaatsen.
- `.pages.yml`: de instellingen van Pages CMS.

## Goed om te weten
- In `index.html` staan dezelfde teksten nog als reserve. De waarden uit `content/` gaan altijd voor.
- Nieuwe pagina's of nieuwe onderdelen toevoegen kan niet via het CMS, daarvoor pas je de code aan.
- Pas je een tekst met een link erin aan, bewaar de link dan zoals ze is.

## Instagram bij Nieuws

1. Zet het Instagramaccount van de school om naar een professioneel account (Zakelijk of Creator).
2. Maak een account op https://behold.so, koppel Instagram en maak een feed van het type JSON.
3. Kopieer de feedlink (https://feeds.behold.so/...).
4. Plak ze in Pages CMS bij "Salto Humano: Instagram bij Nieuws" en bewaar.

Zolang het veld leeg is, toont de pagina alleen de knop "Volg ons op Instagram".
De gratis versie toont 6 berichten, ververst dagelijks en heeft een maandlimiet op weergaven.

## Contactformulieren (Salto Humano en Park Uniek)

De formulieren werken via Netlify Forms. Eenmalig instellen in Netlify:

1. Open de site > Forms > Enable form detection.
2. Publiceer de site opnieuw (Netlify vindt de formulieren pas bij een nieuwe publicatie).
3. Voeg bij "Form submission notifications" twee e-mailmeldingen toe: formulier "contact" naar info@campusdereynaert.be en formulier "contact-parkuniek" naar info@parkuniek.be.
4. Verstuur met elk formulier een testbericht op de echte website.

In het voorbeeldbestand kunnen de formulieren niets verzenden.

