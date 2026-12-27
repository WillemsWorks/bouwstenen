> **Intern werkdocument van Paul Willems (WillemsWorks) — niet bedoeld om extern te delen.** Dit bestand staat in een openbare repository omdat de Bouwstenen-site daaruit wordt gepubliceerd. Deel of hergebruik het niet zonder toestemming.

# Bereikbaarheid van digestbronnen

*Bijgehouden door de wekelijkse digest-taak en nagelopen in de maandelijkse catch-up. Regels: zie `instructies/weekly-digest.md`, "Toegang tot bronnen en bronnenbeheer". Eerste meting: 6 en 7 december 2026 (digest week 49, in een chat).*

Uitkomsten: **ok** = leesbaar met datums · **zonder datums** = leesbaar, maar datums ontbreken · **leeg** = geen artikelen zichtbaar · **fout** = client_error/geblokkeerd · **robots** = robots.txt weigert · **muur** = betaal- of browsercontrole.

| Bron | Geprobeerde URL | Uitkomst 2026-12-06 | Status |
|---|---|---|---|
| ManagementSite | managementsite.nl | ok | goed |
| Installatie.nl | installatie.nl/categorie/nieuws/ | ok (de pagina /nieuws/ gaf geen artikelen) | goed, gebruik de categoriepagina |
| Solar Magazine | solarmagazine.nl | ok | goed |
| BCG | bcg.com/publications | ok | goed |
| Gallup | gallup.com/topic/workplace.aspx | ok (workplace/topic/news.aspx: fout; gallup.com/workplace: zonder datums) | goed, gebruik topic/workplace.aspx |
| Simon Sinek | simonsinek.com | ok | goed |
| Deborah Nas | deborahnas.com/blog-innovatie-technologie-trends | ok, maar datums alleen dag en maand, zonder jaar (hoofdsite deborahnas.com: leesbaar, toont geen blogposts) | goed, jaar uit de posttekst of paginabron bevestigen |
| McKinsey | mckinsey.com/featured-insights/latest-thinking | fout | let op |
| Techniek Nederland | technieknederland.nl/nieuws/ | fout | let op |
| MT/Sprout | mt.nl, mtsprout.nl/author/remcoclaassen | fout | let op |
| AI Report | aireport.email | robots | let op; vaste bron, Paul luistert zelf |
| Energeia | energeia.nl | robots | let op |
| Emerce | emerce.nl | muur (browsercontrole) | let op |
| MIT Sloan Management Review | sloanreview.mit.edu | zonder datums, oude inhoud | let op |
| Deloitte Insights | deloitte.com/global/en/insights.html | zonder datums | let op |
| Jitske Kramer | jitskekramer.substack.com | leeg (oude kopie) | let op |
| Erin Meyer | erinmeyer.com | leeg | let op |
| Marcus Buckingham | marcusbuckingham.com | leeg | let op |

Eerdere run op 6 december 2026 (geplande taak): alle pagina's mislukten omdat de toestemming voor WebFetch onbeantwoord bleef. Dat telt niet als fout van de bron.

Status "let op" = eenmaal niet bruikbaar. "Onder verdenking" volgt bij twee runs achter elkaar niet bruikbaar.

## Run 13 december 2026 (digest week 50, geplande taak)

Meerdere eerste pogingen mislukten omdat niemand de WebFetch-toestemming kon geven; links uit zoekresultaten konden deels wel worden geopend. Een toestemmingsweigering telt niet als fout van de bron.

| Bron | Geopende URL | Uitkomst 2026-12-13 | Status |
|---|---|---|---|
| ManagementSite | managementsite.nl | ok | goed |
| Installatie.nl | installatie.nl/categorie/nieuws/ | ok | goed |
| Solar Magazine | solarmagazine.nl | ok | goed |
| BCG | bcg.com/publications | ok | goed |
| Techniek Nederland | artikelpagina via zoekresultaat | ok | goed via artikellink |
| Gallup | gallup.com/workplace/insights.aspx | zonder datums (topic/workplace.aspx: geen toestemming) | goed, niet opnieuw beoordeeld |
| Steve Blank | steveblank.com | ok | goed |
| Marcus Sheridan | marcussheridan.com | zonder datums | let op |
| Emerce | emerce.nl (artikel) | muur (browsercontrole) | onder verdenking |
| MIT Sloan Management Review | sloanreview.mit.edu (artikel) | robots | onder verdenking |

Niet geopend deze run: McKinsey, Deloitte, MT/Sprout, AI Report, Energeia, Motivaction, Market Response, Locatus, TVVL, Warmtepompen.nl.

## Run 20 december 2026 (digest week 51, geplande taak)

Directe pagina's (homepages, nieuwsoverzichten) waren niet te openen: de WebFetch-toestemming bleef onbeantwoord. Alleen links uit zoekresultaten waren leesbaar. Een toestemmingsweigering telt niet als fout van de bron.

| Bron | Geopende URL | Uitkomst 2026-12-20 | Status |
|---|---|---|---|
| Solar Magazine | solarmagazine.nl/laatste-nieuws (via zoekresultaat) | ok, met datums | goed |
| HBR | hbr.org/2026/12/is-your-sales-team-built-for-the-ai-era | betaalmuur (alleen samenvatting) | zoals bekend |
| MT/Sprout | mtsprout.nl must-reads week 50 | alleen roundup, geen volledige artikelen | let op |
| Emerce | emerce.nl/opinie/column-2027-... | muur (browsercontrole) | onder verdenking |
| Techniek Nederland | technieknederland.nl/nieuwsberichten/... | client_error | let op |
| Installatie.nl | artikelpagina via zoekresultaat | ok (artikel van 20 oktober) | goed |
| BCG | bcg.com/publications/2026/... (via zoekresultaat) | ok, maar artikel van maart | goed |

Niet geopend deze run (geen toestemming, niet via zoekresultaat gevonden): ManagementSite-homepage, Gallup-overzicht, McKinsey-overzicht, Deloitte, MIT Sloan, AI Report, Energeia, TVVL, Warmtepompen.nl, Motivaction, Market Response, Locatus, Korn Ferry, CCL, Accenture.


## Run 27 december 2026 (digest week 52, geplande taak)

Directe pagina's waren grotendeels niet te openen: de WebFetch-toestemming bleef onbeantwoord (PROVENANCE_REQUIRED). Links uit zoekresultaten waren wel leesbaar. Een toestemmingsweigering telt niet als fout van de bron.

| Bron | Geopende URL | Uitkomst 2026-12-27 | Status |
|---|---|---|---|
| Kotter Inc. | kotterinc.com/category/type/blog | ok, met datums | goed |
| Gallup | gallup.com/workplace/717773/... (via zoekresultaat) | ok, met datums en methode | goed |
| Solar Magazine | solarmagazine.nl/nieuws-zonne-energie/i45564/... (via zoekresultaat) | ok, maar al in digest week 50 via Installatie.nl | goed |
| Installatie.nl | artikelen via zoekresultaat | ok, maar alle gevonden artikelen ouder dan 14 dagen | goed |
| Techniek Nederland | nieuws- en persberichten via zoekresultaat | ok, maar ouder dan 14 dagen (26 oktober, 25 juni) | goed |
| BCG | bcg.com/publications/2026/why-ai-change-... | ok, maar artikel van mei | goed |
| Amy Edmondson, Gallup-overzicht, ManagementSite-homepage, Installatie.nl-overzicht, Solar Magazine-overzicht, BCG-overzicht | directe pagina's | geen toestemming (niet beoordeeld) | n.v.t. |

Niet geopend deze run: HBR, McKinsey, Deloitte, MIT Sloan, MT/Sprout, Emerce, AI Report, Energeia, TVVL, Warmtepompen.nl, Motivaction, Market Response, Locatus, Korn Ferry, CCL, Accenture. Gartner staat niet op de bronnenlijst en is niet geopend.
