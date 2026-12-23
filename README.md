# Epstein Mapped

A map of the people, links and source rows in the released Epstein files. Every claim on the site opens to the exact quote, the page and the source link behind it.

**Status: pre-release.** The public site is not live yet. It waits on legal review, a domain, a corrections contact and a human reviewer.

## Disclaimer

This site maps public records: court filings, government releases and flight logs. It shows what the documents say. A mention, link or place is not proof of guilt or wrongdoing. Report a correction at https://github.com/Arkhos-Overlord/epstein-mapped/issues.

## Numbers in the current data drop (merge-007)

| Item | Count |
| --- | --- |
| People | 374 |
| People with at least one checked quote | 222 |
| People shown as verified on the map | 193 |
| Links between people | 22,976 |
| Evidence rows | 108,045 |
| Sources | 1,109 |
| Places | 50 |
| Place links | 154, on 75 people |
| Validator checks | 56, all pass |

## How a claim is checked

A row counts as checked only when all three are true:

1. Its source class is primary: a court filing, government release, flight log or official document.
2. A reviewer marked it machine checked, visually page checked or browser text checked.
3. It carries a non-empty quote.

Labels say what kind of row it is: passenger on a flight log, email sender to recipient, co-mention in one document, or employment.

## Heat

Heat is a 0 to 64 score. It rises with the amount of checked evidence that names a person, and falls when a person only appears next to others. It is a reading aid for the map, not a judgement. The map split and heat are frozen at merge-006, so 29 people whose only checked quote is a recovered row stay grey on the map.

## Places

A person is linked to a place when a checked row that names them also carries the place name, the place code or a real alias of it. Each link opens to the rows behind it, each with its quote and source link. Shown rows are capped and de-duplicated; the true count is always shown.

## Recovered text

An earlier build dropped many email body rows because a header line was read as the quote. A recovery pass found 47,291 valid quotes among them.

- 11,448 are tied to a person by an existing sender or recipient link. They show in the notes in their own labelled group, Recovered text.
- 35,875 are left out because no person row links to them.

Recovered rows never mix into the normal claim list.

## What stays redacted

- 28 anonymized flight passengers appear only as "Passenger, unverified", with no quote and no links. Their raw rows are kept out of the site.
- Victim and minor material is never shown.
- 60,194 rows were stopped by the safety filter. They carry no quote and stay out.

## Known gaps

- 4,751 unresolved rows, mostly people who could not be matched to a named person with confidence.
- 7,532 page pointers in the human review queue are still open.
- Flight shard 3 was never rebuilt.
- Some early audio and video pages are not parsed.
- 50,098 image-only ids have not been read yet.

All of these are listed in the site's Method page.

## Corrections

Found a wrong name, wrong label or a broken link? Open an issue at https://github.com/Arkhos-Overlord/epstein-mapped/issues with the person, the quote and the source. Wrong entries get fixed or taken down.
