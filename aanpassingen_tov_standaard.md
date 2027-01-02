# Overzicht van Aanpassingen aan het Minimal Mistakes Thema

Dit document beschrijft de aanpassingen die zijn gedaan aan de standaard-installatie van het Jekyll-thema "Minimal Mistakes". Het doel is om bij een toekomstige update van het thema snel inzicht te hebben in welke bestanden zijn aangepast en welke stappen nodig zijn om de aanpassingen opnieuw te integreren.

---

## 1. Overschreven sjablonen

Deze bestanden vervangen de versie van het thema. Een thema-update raakt ze niet, maar verbeteringen uit het thema komen er ook niet vanzelf in. Vergelijk ze na een update met de nieuwe themaversie.

| Bestand | Wat er anders is |
| --- | --- |
| `_includes/masthead.html` | Eigen menubalk. De klassen `greedy-nav`, `visible-links`, `hidden-links` en `search__toggle` moeten blijven: `main.min.js` van het thema gebruikt ze. |
| `_includes/footer.html` | Eén regel met jaartal en links. |
| `_includes/archive-single.html` | Een bericht als regel: datum, titel, samenvatting en beeld. Met `beeld=false` vervalt het beeld (startpagina). De oude `grid`-weergave bestaat niet meer. |
| `_includes/related-posts-grid.html` | Drie verwante berichten, in dezelfde regels. |
| `_layouts/default.html`, `dashboard.html` | Laden de menubalk zonder cache, zodat de actieve pagina klopt. |
| `_layouts/single.html` | Foto achter de menubalk, met daaroverheen een leesvlak. |
| `_layouts/archive.html`, `splash.html` | Zelfde paginakop en breedte als de rest. |

Eigen onderdelen, dus zonder tegenhanger in het thema: `_includes/datum.html` (Nederlandse datum), `foto.html`, `kop.html` en `inhoudsopgave.html` (verschijnt vanaf drie tussenkoppen).

`_includes/kopregels.html` laadt `head.html` van het thema en zet een versienummer achter `main.css`, zodat browsers na elke publicatie de nieuwe opmaak ophalen. Ook `inhetnieuws.css` en `inhetnieuws.js` hebben zo'n nummer.

De startpagina is `index.html` zelf. Het nieuwste bericht, de vier berichten daarna en het nieuws komen er automatisch in.

---

## 2. Stijl (`assets/css/main.scss`)

De regel: **de pagina is grijs, zodat de foto's van Woudenberg de kleur brengen.**

* **Gebruik tokens** (`var(--…)`, bovenin het bestand) en nooit een losse kleur. Licht en donker volgen de instelling van de bezoeker.
* **Kleur heeft betekenis:** blauw is werk, groenblauw is privé, en het woord staat er altijd bij. Links herken je aan de streep.
* **Platte vlakken**, zonder schaduw.
* **Matglas** alleen op de foto van de startpagina. Langere tekst staat op een dicht leesvlak.
* **Andere foto in de opening?** Meet het contrast opnieuw; `--sluier` en `--glas` zijn op de huidige twee foto's afgestemd.
* **Letter:** Geist, vanaf de eigen site (`assets/fonts/`, licentie erbij).

`assets/css/inhetnieuws.css` stijlt `/inhetnieuws/` met dezelfde tokens. De klassen en id's daarin horen bij `assets/js/inhetnieuws.js`.

**Voor een nieuw bericht:** zet `description:` in de front matter. Die ene zin staat in de overzichten, op de startpagina en in zoekmachines; zonder `description` wordt het begin van de tekst afgekapt. Een kopfoto (`header.image`) is liggend en minstens 1500 pixels breed.

---

## 3. Wat géén aanpassing (meer) is

* `feature_row`: de pagina's `/projecten/` en `/projects/dashboards/` gebruiken de standaard `feature_row`-include van het thema. Gebruik in de front matter dus `url:` (niet `btn_link:`). Een eigen `_includes/feature_row.html` heeft geen effect en is op 22 augustus 2026 verwijderd.
* De dashboards draaien op eigen subdomeinen; `/spotconverter/`, `/localdashboard/` en `/electiondashboard/` zijn alleen nog redirects (`redirect_to` in de front matter).
