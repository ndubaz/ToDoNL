# Backlog

Bugs, shortcuts and unverified items. Fixed in one batch when Nick says "execute the backlog".

## v2
- **Web Push notifications.** Not in v1. Needs a push backend (a small server or edge function holding subscriptions), VAPID keys, and a sender that runs after each weekly refresh. Deployment decision for Nick: Vercel function + a KV store, or keep the ICS calendar route. Until then the New tab badge and the ICS export are the notification paths.
- Cross-device sync of plan and notes (currently per device, JSON export/import only).

## Repo and deployment
- The weekly routine is bound to the build session because a routine made from the session tool carries no repository and cannot push (verified 5 Nov 2026: 403 on push). A routine created in the claude.ai UI with the repo selected would run in a clean session each week; switch when convenient.
- Fixed in 2.0 (4 Nov 2026): every finding of the 1.1 audit except the two noted under Code.
- The app was built in `ndubaz/ToDoNL` (the repo attached to the build session; the session could not create `ndubaz/Rondom`). Rename the repo to Rondom on GitHub if you want the name to match; Vercel follows renames.
- `main` was created from the first build branch `claude/serene-clarke-rx8vgi`. Set `main` as the default branch in GitHub settings if it is not.

## Data: unverified or dropped in the 4 Nov 2026 baseline
- Venue agenda URLs that returned 404, 503 or blocked the fetch from the build session: Johan Cruijff ArenA and Lanxess Arena (homepage only), Mitsubishi Electric Halle (homepage only), AFAS Dome, Lotto Arena, Forest National, ING Arena (block plain fetches; sitemap plus cookie jar worked), PSD Bank Dome, Westfalenhalle and Festhalle (503). Ticketmaster (.nl, .be, .de, .fr), Eventim, Teleticketservice and Fnac Spectacles are unreachable from the session, so `priceFrom` is null for all Belgian concerts and KPOP.FLEX 2027 and KCON Europe 2027 are unverified rather than disproven.
- Venue `parking`, `train` and `lez` notes come from general knowledge, not from the venue pages. Check before relying on them; the LEZ rules in Antwerp, Brussels and Amsterdam change.
- Dropped for radius after OSRM routing (just over 3 h, tier 2): Louvre-Lens exhibitions (185 min), Centre Pompidou-Metz (200 min), Eurosonic Groningen (235), Formula E Zandvoort (195), WorldSBK Assen (220), Kaasmarkt Alkmaar opening (195), KLM Open (190). Tier 1 entries between 180 and 240 min were kept with `tierException`. Ask Nick whether tier 2 should get the same exception.
- Dropped for other reasons: Oerol (370 min), Texel fly-in (275), Ballonfeesten Joure (225), Von der Heydt "Wege in die Moderne" (no end date published), TXT Antwerp 12 Jun 2027 (tour dates only on Soompi, no official source), Luxembourg Fête nationale duplicate (kept the military-tagged entry).
- Projected entries (55 events, 1 concert) need their official page checked when it updates. Notable: Tomorrowland 2027 (tomorrowland.com blocked from the session), Kölner Karneval 2027 route and times, Kattenstoet Ieper 2027, Memorial Day Margraten 2027 (defensie.nl agenda page 404), Nationale Taptoe 2027 (now at Brabanthallen 's-Hertogenbosch, not Ahoy), Tag der Bundeswehr 2027 sites, Dürkheimer Wurstmarkt (site TLS failure), ATEEZ Amsterdam 12 Apr 2027 (venue not confirmed), Sinterklaas intocht Grave (news source only).
- Leads not researched or not resolvable from the session: Musikfest der Bundeswehr Düsseldorf (Sep 2027, tier 2 for Nick; domain blocked), Menin Gate centenary ceremonies July 2027, Tilburgse Kermis (included from tilburg.nl; organizer site has a broken TLS certificate), Oktoberfest Düsseldorf (Schützenplatz Eller; visitduesseldorf pages 404), Kölner Oktoberfest (500), Heroes Dutch Comic Con (blocked), Salon du Chocolat Brussels (525), Zythos beer festival (no 2027 info), Comic Con Brussels, Oldtimer Fly-In Schaffen-Diest, Kleine-Brogel spotters day (usually the Friday before Sanicole), Ursel Avia, Volkel open day, Jets and Props Stavelot, Keep Them Rolling convoys, Wings of Liberation events, Musée Royal de l'Armée, Belgian Defence open days 2027, Landmachtdagen 2027, Luchtmachtdagen 2027 (no edition since 2019), small K-pop club shows listed on nlkpoptours.nl without an official venue page (ONEUS, ARTMS, VERIVERY, NEWBEAT, NTX, EVNNE, oceanfromtheblue).
- Prices null where ticket pages are JavaScript-only: Graspop, Lowlands, Pukkelpop, North Sea Jazz, Rock am Ring, Paaspop, Kölner Lichter, Libramont, several museums (Mauritshuis, Kunsthal, La Boverie, Museum Ludwig) and all Beat-venue concerts.
- The brief's assumptions that turned out wrong and were corrected in the data: Maastricht carnival 2027 is 7 to 9 Feb (not 14 to 16); Sanicole's Sunset Airshow is on the Saturday; Paris Air Show 2027 is 14 to 20 Jun (public days 19 and 20 Jun); the Dutch GP ended with 2026; Marinedagen moved to 2028; Parkpop ended in 2023; World Gymnastics 2027 is in Chengdu, not Rotterdam; Eurovision 2027 is in Burgas.

## Added 4 Nov 2026 (2.0 research)
- Eros Ramazzotti at Forest National 14 Apr 2028 is projected: the Beat venue sites redirect to a login, so the date comes from the tour announcement. Ziggo Dome Amsterdam 2028 date not visible yet (the 2027 leg moved to 2028).
- Laura Pausini Ziggo Dome 24 Nov 2027 is projected (venue agenda is script-rendered, laurapausini.com tour page 404).
- Festival du Film Italien de Villerupt dates come from a Luxembourg listings page (official site returned an empty page).
- Kunstbende Limburg 2027 dropped: kunstbende.nl pages did not load; worth adding when the regional round is announced (usually March, Sittard).
- ESA ESTEC Open Day 2027 dropped for radius (185 min, tier 1 would need `tierException`; ask Nick).
- Sanremo 2027 winners' tour (Paris date in the week of 16 Feb 2027) and Belgian Eurosong 2027 final: re-check in February.
- Not found with dated pages: SCHUNCK Heerlen teen courses (agenda is script-rendered; the programme PDF was not read), Bonnefanten teen workshops, Kunstpalast and Aachen museum holiday courses for 2027, K-pop dance and manga workshops, Bokrijk craft weekend 2027.
- Four Stade de France French rap shows were removed because nobody in the household fits; the validator now refuses an empty `for`.

## From the 11 Nov 2026 refresh
- Leads without an official page: TXT "STEAL THE WIND" Amsterdam 10 Jun, Antwerp 12 Jun, Köln 14 Jun 2027 (tier 1 for Alma if confirmed); EVNNE at Kantine Köln 19 Feb 2027; PSD Bank Dome 2027 shows (Five Finger Death Punch 26 Jan, Rod Stewart 3 Jun, Don Omar 27 Jun, Fontaines D.C. 24 Aug, Foreigner 16 Oct); Westfalenhalle die ärzte 12 to 14 Apr 2027; Céline Dion Plenitude Arena May 2027 (no individual dates published); aespa Accor Arena 2 Feb 2027 possibly sold out (listings site only); Veilchendienstagszug Mönchengladbach 9 Feb 2027 (organizer site unreachable); Christmas Garden Köln, Winterlichter Schloss Rheydt, Parkleuchten Grugapark 2027, Schlossleuchten Drachenburg 2027 (no reachable official dates).
- Sinterklaas intocht Grave 14 Nov 2026: only press sources; NTR and municipality pages did not confirm.
- Hosts blocked or broken for the refresh: psdbankdome.de (bad TLS certificate), westfalenhalle.de and festhalle.de (503), tomorrowland.com, superprestige.be, jumpingmechelen.com, kattenstoet.be (503), hollandfestival.nl (403), mkv-mg.de.
- 48 of the 91 new concerts are tier 3 arena shows; if Nick finds the concert lane too noisy, raise the bar in UPDATE.md step 2 to tier 1 and 2 only.

## From the 18 Nov 2026 refresh
- Unresolved leads: TXT June 2027 (Amsterdam, Antwerp, Köln; txtofficial.com blocked), EVNNE Kantine Köln 19 Feb 2027 (Eventim lists it, kantine.com does not), PSD Bank Dome 2027 (Five Finger Death Punch 26 Jan, Rod Stewart 3 Jun, Foreigner 16 Oct, Fontaines D.C. 24 Aug), Céline Dion Plenitude Arena May 2027 (no individual dates), ATEEZ Ziggo Dome 12 Apr 2027 (not on the venue agenda; drop if still absent on 2 Dec), Westlife 24 Nov 2026 may be at the Lotto Arena rather than AFAS Dome (unverified), FACTS Gent spring edition 3 to 4 Apr 2027 (not added; fall edition stays projected), Eurovision German final 2027 (February, no venue), Quatre Jours de Dunkerque and Ironman Frankfurt 2027 dates.
- Dunkerque carnival 2027 is projected from the calendar pattern because ville-dunkerque.fr blocks the fetcher; confirm or drop in January.
- Working venue-reading methods for the sweep (keep in UPDATE.md): Ziggo Dome API paginates with ?offset=N&limit=20 and detail needs a trailing slash; Lanxess has a JSON export at /events-tickets/eventkalender/export/JSON/out.json; Beat venues via sitemap slugs plus _next/data/<buildId>/<lang>/event/<slug>.json; Accor Arena full agenda at /en/events-and-tickets?view=calendar; ING Arena dates only on show pages.

## Workarounds found 18 Nov 2026
- Solved: PSD Bank Dome (wrong domain; real one psd-bank-dome.de), Mitsubishi Electric Halle (D.LIVE data endpoint), Westfalenhalle (westfalenhalle.de event finder), Festhalle (Messe Frankfurt API through the browser), tomorrowland.com (readable; no summer 2027 dates published yet), stalled confirmations (triage orders oldest check first; budget raised to 120 fetches). `scripts/venue-feeds.mjs` and `scripts/venue-browse.mjs` hold the methods.
- ATEEZ 2027: the label announced Amsterdam 12 Apr, Köln 15 Apr and Antwerp 17 Apr without venues; all three are listed as projected with the city as the place. Move each to its venue when a venue page appears.
- Still open: TXT 2027 European cities (label says more information to come); superprestige.be and jumpingmechelen.com (the session network refuses both hosts: add them to the environment's allowed hosts, or accept the Sporza calendar as the basis and leave them projected); ville-dunkerque.fr (403 to automated clients; try `venue-browse.mjs` in January); the Beat venues and Accor Arena are not in `venue-feeds.mjs` yet (their data endpoints work by hand).
- Radius decision for Nick: Main Square Festival Arras (195 min, tier 2) and the Saint-Nicolas parade in Nancy (240 min, tier 2) were skipped. Options are in the 18 Nov report.

## Antwerp pass, 18 Nov 2026
- Weak dates to confirm: Antwerp Pride 2027 (organizer still choosing the week), New Year's Eve fireworks 2026 (projected from last year's press release), Museumnacht 7 Aug 2027 (date from the Rubenshuis calendar, not the organizer), Bierpassie Weekend hours (last edition's), start times and prices for the Concertgebouw and Petrenko concerts (Antwerp Symphony site queues).
- Not found with dates: Antwerpen Proeft (probably 6 to 9 May 2027), Cultuurmarkt, Borgerrio, Linkerwoofer, Fire Is Gold, Zomer van Antwerpen, Antwerp Fashion Festival, Stampe Fly-In 2027, any military or aviation open day, the 4 Sep liberation commemoration, Snijders&Rockoxhuis Rubens notebook show (two official start dates conflict), MAS "We are here" (end date conflict).
- Not read: Opera Ballet Vlaanderen, Visit Mechelen, Hof van Busleyden, Kazerne Dossin, De Roma, Trix beyond its first page, Lier, Turnhout, Geel, Kalmthout. visit.antwerpen.be and antwerpen.be refuse automated clients; use the press rooms in docs/ANTWERP.md.
- Il Volo at Forest National 10 Oct 2027 is not in the venue's listing (feed check); confirm or remove on 25 Nov.
- Premier League Darts at AFAS Dome 25 Mar 2027 appears in the feed; not added (sport at a concert venue). Add if wanted.

## K-pop sweep, 21 Nov 2026
- Not added (lower priority, Korean band and R&B rather than idol K-pop): Catch The Young 27 Nov 2026 Zonnehuis Amsterdam, Jooyoung 6 Dec 2026 Amsterdam (venue unknown), oceanfromtheblue 27 Mar 2027 Q-Factory. Add if Alma follows them.
- K-pop sources that refuse automated clients: Ticketmaster (all countries), Eventim, Fnac Spectacles, Weverse notices, kpopofficial.com tag pages (429), KQ, Starship, SM and JYP artist pages (script shells), YG concert pages (dates in images). A Ticketmaster Discovery API key would open the biggest of these; see the 21 Nov report.

## Italian and Eurovision sweep, 21 Nov 2026
- Not added: Giovanni Zarrella (Rockhal 18 Apr, Lanxess 22 Apr 2027; German TV singer, outside the Sanremo sphere), Essyla (Ottignies 10 Apr 2027; Songkick only), Talco (Melkweg 14 May 2027; ska-punk). Add any on request.
- Blocked: eurovision.tv, eurovision.com, eurovisionworld.com, ebu.ch and Den Atelier (Cloudflare), rockol.it and TivoliVredenburg (403), TicketOne and Eventim (connection reset).
- Check after 11 Dec 2026: the Sanremo 2027 cast, then each cast member's tour pages; after the festival, the Italia 2027 Paris show line-up and ticket sale.

## Tour radar seed, 21 Nov 2026
- 39 of 58 tours rest on lead sources (Billboard, Soompi, All Music Italia, Kpop Concerts Europe) because the official sites block automated reads or render dates by script. Upgrade them to confirmed as official pages are read.
- No tours announced in the window by most Eurovision acts or K-pop-adjacent groups (Santos Bravos, XG, &TEAM, NiziU, JO1, INI, BE:FIRST, VCHA, dear ALICE); the radar lists those groups as they announce.
- Conflicts left null: NEXZ Kuala Lumpur date, Stray Kids second nights in Paris, London and Munich (fan sites only), Rod Stewart mid-tour dates, Gigi D'Alessio European cities.

## From the 25 Nov 2026 refresh
- Venue feeds flag Il Volo at Forest National (10 Oct 2027) as missing because be-at sitemaps drop some events whose event pages still work. Before acting on a missingFromVenue flag for a be-at venue, open the event page.
- Rotterdam Ahoy returns a Cloudflare 403 to every reader; Ahoy shows reach the data only through promoters and ticket partners.
- Leads not added (no official listing): oceanfromtheblue "Back To Blue" at Q-Factory Amsterdam 27 Mar 2027 and Catch The Young "IGNITE EVOLVE" at Zonnehuis Amsterdam 27 Nov 2026 (both NL KPOP TOURS only).
- Giovanni Zarrella again surfaced at Rockhal 18 Apr, Lanxess 22 Apr and Westfalenhalle 26 Apr 2027 (official venue pages); left out per the 21 Nov decision. Add on request.
- Heerlen carnival parade 7 Feb 2027 is projected from the 2026 traffic order; Winkbülle site down. Sittard (De Marotte) and Roermond parades not found.
- Antwerp Pride 2027: antwerppride.be counts down to 4 Aug 2027; our 11 to 15 Aug dates stay projected until the site shows the programme.
- Snijders&Rockoxhuis Rubens notebook show: Visit Antwerp press release of 17 Nov gives 30 Sep 2027 to 13 Jan 2028; settles the earlier start-date conflict once added.
- Eurovision 2027: NPO does not take part; Eurovision in Concert 3 Apr 2027 still listed by its organiser. Re-check monthly.
- Not found yet: Luchtmachtdagen 2027 (Eindhoven runway closed February to July 2027), GLOW 2027 dates, Cultuurmarkt 2027 (site down), Fire Is Gold 2027 (domain now a parking page).
- Watch scan failures: TWICE tour page (navigation during read), Nemo (403), Eurovision in Concert (503).

## From the 2 Dec 2026 refresh
- Royal Greenhouses of Laeken 16 Apr to 9 May 2027 is projected from the 2026 dates; the official site publishes 2027 dates early in 2027.
- Art Brussels 15 to 18 Apr 2027: dates from the Brussels Expo agenda; the fair's own 2027 page is not online.
- Beatrice Rana with the Antwerp Symphony Orchestra 10 Mar 2027: start time and price not read (orchestra site behind a queue page).
- Leads not added: Ig Nobel ceremony at Koningin Elisabethzaal 5 Sep 2027 (VRT report only), ITABE FEST Molenbeek 13 to 14 Mar 2027 (Facebook only), Beaufort Triennial 2027 (press summary only), Sarah Engels at Die Kantine 4 Apr 2027 (Eventim 502), The Kolors at den Atelier 10 Oct 2027 (Shotgun only), Catch The Young (still NL KPOP TOURS only).
- Skipped by choice: Powerwolf at Rockhal 27 Oct 2027 and The World of Hans Zimmer at Rockhal 15 and 16 Apr 2028 (acts already listed nearer); Paris dates for MIKA, Chase Atlantic and Airbourne.
- Belgian Air Force Days look biennial (last 27 to 28 Jun 2026); confirm that no 2027 edition is planned.
- Blocked or failing: Ahoy (403 again), hollandfestival.nl and atelier.lu (Cloudflare 403), museumnacht.amsterdam (429), mosseldagyerseke.nl (502), Ticketmaster and Eventim (403 or 502). Accor Arena agenda URL for Italia 2027 returns 404. Deutsche Bank Park agenda shows December 2026 only. ING Arena show pages hit a bot check after a few reads; its WordPress API (/wp-json/wp/v2/show) lists all shows. MECC agenda reads through /wp-json/wp/v2/ajde_events.
- Bon Jovi Nijmegen (Goffertpark) 1 Jun and Düsseldorf 8 Jun 2027: Far Out Magazine only; add as concerts once Mojo or the venue lists them.
- TXT and ENHYPEN 2027 tours are not on the Tour radar (announced before it was seeded); their European dates are in concerts.json.
- Watch scan failures: la-madeleine (navigation during read), Nemo (403), Eurovision in Concert (503). Clara Ysé at AB matched the act Clara; exclusion added.

## Code
- Plan conflicts consider only entries spanning 3 days or fewer; long-running exhibitions never clash.
- Deep links to the Browse filters (kind, country, month) are not in the hash; only tabs and entries are.
- Pinch zoom on the map uses two pointers; trackpad pinch on desktop is not handled (wheel zoom is).
- Follows match by substring on name, venue, city and tags; a short word like "Ro" matches too much. Use names.
