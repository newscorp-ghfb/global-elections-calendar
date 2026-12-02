# Elections calendar health

- Generated: 2026-12-02T00:15:59.716650Z
- Outcome: published
- Verdict: red
- Severity: error
- Data as of: 2026-11-19T00:13:04.866749Z
- Feed: 311730 bytes of a 524288 byte budget

## Run

No run reasons.

## Sources

| Source | Severity | Acceptance | Served data fetched | Open reasons |
| --- | --- | --- | --- | --- |
| ElectionGuide | warning | quarantined | 2026-11-28T00:13:51.528746Z | 1 |
| OSCE\/ODIHR | ok | promoted | 2026-12-02T00:16:02.799547Z | 0 |
| Wikipedia | error | fallback | 2026-11-19T00:13:04.866749Z | 5 (+2 known) |
| NDI | warning | promoted | 2026-12-02T00:16:01.436481Z | 0 (+1 known) |
| A\-WEB | warning | promoted | 2026-12-02T00:16:02.718760Z | 0 (+2 known) |
| EISA | warning | promoted | 2026-12-02T00:16:05.399280Z | 0 (+1 known) |
| IPU | warning | promoted | 2026-12-02T00:16:03.569381Z | 0 (+1 known) |
| Carter Center | ok | promoted | 2026-12-02T00:16:03.314767Z | 0 |
| EEAS | ok | promoted | 2026-12-02T00:16:03.946171Z | 0 |

## ElectionGuide

- Download: ok; HTTP 200; 908074 bytes, 3 attempts, 3819 ms; pages 3 of 3 ok, 0 failed, stop complete; url https\:\/\/www\.electionguide\.org\/elections\/type\/upcoming\/
- Parse: parser 2\.0; 326 units (224 parsed, 0 partial, 2 unparsed, 100 ignored); 224 claims; relevance 0 in or after the window, 0 unknown, 2 before it; 186 ms
- Ignored: duplicate 100
- Coverage: all: 3 pages, 326 units, ok
- Snapshot: quarantined; fallback yes; served 7e62d2c6020d41518f53c1010aea54fdc193daeab5708b821932a151fc1a0194, fetched 2026-11-28T00:13:51.528746Z; baseline units 328; comparable yes
- Match: 12 of 29 eligible matched, 17 unmatched, 6 fresh peers, informative yes

### Reasons

- **warning** sudden\_drop: anticipated\: claims fell from 1 to 0 \(candidate\: units 100\, claims 0\) — to acknowledge: scope {stage: snapshot, year: null, page: anticipated}; to accept the drop: accept_drop with this scope and the candidate's counts
- **info** provisional\_changes: new or changed claims from an incomplete fetch\: 10
- **info** units\_disappeared: listed events no longer listed\: 1

### No longer listed

- No longer listed by ElectionGuide\: Somalia \| Somali Presidency \| 2026\-12\-31 \(t\) \| 2026\-12\-31 \(t\) \| Date not confirmed \| No\, was 2026\-12\-31 \(t\) to 2026\-12\-31 \(t\)

## OSCE\/ODIHR

- Download: ok; HTTP 200; 754576 bytes, 1 attempts, 2495 ms; pages 1 of 1 ok, 0 failed, stop complete; url https\:\/\/odihr\.osce\.org\/odihr\/elections
- Parse: parser 2\.0; 634 units (173 parsed, 7 partial, 454 unparsed, 0 ignored); 180 claims; relevance 0 in or after the window, 0 unknown, 461 before it; 194 ms
- Ignored: none
- Coverage: all: 1 pages, 634 units, ok
- Snapshot: promoted; fallback no; served 5ac34b32ee9f8a01ebff7ffce54482952d8254e970f180a1ecdcb72d08aa3d1a, fetched 2026-12-02T00:16:02.799547Z; baseline units 634; comparable yes
- Match: 1 of 4 eligible matched, 3 unmatched, 2 fresh peers, informative no

### Reasons

No reasons.

## Wikipedia

- Download: layout\_not\_recognised; HTTP 200; 603018 bytes, 4 attempts, 1330 ms; pages 0 of 4 ok, 4 failed, stop complete; url https\:\/\/en\.wikipedia\.org\/w\/api\.php\?action\=parse\&page\=2026\_national\_electoral\_calendar\&prop\=text\%7Crevid\&format\=json\&formatversion\=2\&maxlag\=5
- Parse: parser 2\.0; 0 units (0 parsed, 0 partial, 0 unparsed, 0 ignored); 0 claims; relevance 0 in or after the window, 0 unknown, 0 before it; 88 ms
- Ignored: none
- Coverage: 2026: 2 pages, 0 units, layout\_not\_recognised; 2027: 2 pages, 0 units, layout\_not\_recognised
- Snapshot: fallback; fallback yes; served 34ad360b550f2851d6bba75c8eda8650408ed4322bd874dd9976060b115b3fc6, fetched 2026-11-19T00:13:04.866749Z; baseline units 728; comparable yes
- Match: 11 of 39 eligible matched, 28 unmatched, 7 fresh peers, informative yes

### Reasons

- **error** layout\_not\_recognised: national\-2026 — to acknowledge: scope {stage: parse, year: 2026, page: national\-2026}
- **error** layout\_not\_recognised: national\-2027 — to acknowledge: scope {stage: parse, year: 2027, page: national\-2027}
- **error** layout\_not\_recognised: local\-2026 — to acknowledge: scope {stage: parse, year: 2026, page: local\-2026}
- **error** layout\_not\_recognised: local\-2027 — to acknowledge: scope {stage: parse, year: 2027, page: local\-2027}
- **warning** fallback\_stale: serving data fetched 2026\-11\-19T00\:13\:04\.866749Z — cannot be acknowledged
- **warning** unparsed\_relevant: relevant units unparsed\: 53 — known: all of these units were in the last served data, so the run is not red for it
- **warning** partial\_relevant: relevant units partly parsed\: 64 — known: all of these units were in the last served data, so the run is not red for it

## NDI

- Download: ok; HTTP 200; 342674 bytes, 2 attempts, 1328 ms; pages 2 of 2 ok, 0 failed, stop complete; url https\:\/\/www\.ndi\.org\/elections\-calendar\?page\=0
- Parse: parser 2\.0; 34 units (33 parsed, 1 partial, 0 unparsed, 0 ignored); 34 claims; relevance 0 in or after the window, 1 unknown, 0 before it; 107 ms
- Ignored: none
- Coverage: all: 2 pages, 34 units, ok
- Snapshot: promoted; fallback no; served 4a6b0f94332af3908900751aba622dcfffd109eb7f6b8d03b4d52ac4898ad426, fetched 2026-12-02T00:16:01.436481Z; baseline units 34; comparable yes
- Match: 2 of 3 eligible matched, 1 unmatched, 5 fresh peers, informative no

### Reasons

- **warning** partial\_relevant: relevant units partly parsed\: 1 — known: all of these units were in the last served data, so the run is not red for it

## A\-WEB

- Download: ok; HTTP 200; 49414 bytes, 1 attempts, 869 ms; pages 1 of 1 ok, 0 failed, stop complete; url https\:\/\/www\.aweb\.org\/eng\/bbs\/B0000007\/list\.do\?menuNo\=300052\&option\=all
- Parse: parser 2\.0; 31 units (29 parsed, 1 partial, 1 unparsed, 0 ignored); 30 claims; relevance 0 in or after the window, 2 unknown, 0 before it; 25 ms
- Ignored: none
- Coverage: 2026: 1 pages, 31 units, ok
- Snapshot: promoted; fallback no; served 51b1a954865410c6177cdd94c9d92e7e2efed8f287817e5d42d6c78eb46ee611, fetched 2026-12-02T00:16:02.718760Z; baseline units 31; comparable yes
- Match: 1 of 1 eligible matched, 0 unmatched, 4 fresh peers, informative no

### Reasons

- **warning** unparsed\_relevant: relevant units unparsed\: 1 — known: all of these units were in the last served data, so the run is not red for it
- **warning** partial\_relevant: relevant units partly parsed\: 1 — known: all of these units were in the last served data, so the run is not red for it

### Unparsed samples

- Ghana \| 2026 The Presidential Primaries \| 31 Jan 2026

## EISA

- Download: not\_published\_yet; HTTP 200; 529579 bytes, 2 attempts, 4340 ms; pages 2 of 2 ok, 0 failed, stop complete; url https\:\/\/www\.eisa\.org\/election\-calendar\/
- Parse: parser 2\.0; 22 units (20 parsed, 0 partial, 2 unparsed, 0 ignored); 25 claims; relevance 0 in or after the window, 2 unknown, 0 before it; 48 ms
- Ignored: none
- Coverage: 2026: 1 pages, 22 units, ok; all: 1 pages, 0 units, ok
- Snapshot: promoted; fallback no; served b5dc64eb82697dc61b7943eeac913545249e025a77c60d53cb6fb9315e6ed94a, fetched 2026-12-02T00:16:05.399280Z; baseline units 22; comparable yes
- Match: 2 of 4 eligible matched, 2 unmatched, 4 fresh peers, informative no

### Reasons

- **info** not\_published\_yet: no heading \'eisa african election calendar 2027\'
- **warning** unparsed\_relevant: relevant units unparsed\: 2 — known: all of these units were in the last served data, so the run is not red for it

### Unparsed samples

- Libya \| Presidential \| Postponed from April 2026
- Libya \(from the row above\) \| House of Representatives \| Postponed from April 2026

## IPU

- Download: ok; HTTP 200; 392345 bytes, 1 attempts, 611 ms; pages 1 of 1 ok, 0 failed, stop complete; url https\:\/\/data\.ipu\.org\/elections\/
- Parse: parser 2\.0; 278 units (234 parsed, 0 partial, 4 unparsed, 40 ignored); 234 claims; relevance 4 in or after the window, 0 unknown, 0 before it; 102 ms
- Ignored: appointed\_chamber 28, inactive\_chamber 7, no\_expected\_date 5
- Coverage: all: 1 pages, 278 units, ok
- Snapshot: promoted; fallback no; served 1ec1717e334df5b70745c3906e4b4bf8de754e448cb58671131054524ec2dd46, fetched 2026-12-02T00:16:03.569381Z; baseline units 278; comparable yes
- Match: 1 of 12 eligible matched, 11 unmatched, 5 fresh peers, informative yes

### Reasons

- **info** units\_disappeared: listed events no longer listed\: 1
- **warning** unparsed\_relevant: relevant units unparsed\: 4 — known: all of these units were in the last served data, so the run is not red for it

### Unparsed samples

- Benin \| Senate \| Bicameral \| Upper chamber \| Other \| 30 Jul 2026 \| 30 Jul 2026 \| 30 Jul 2031
- Burkina Faso \| People\'s Legislative Assembly \| Unicameral \| Other \| 27 Mar 2026 \| 27 Mar 2026 \| 31 Jul 2029
- Lesotho \| Senate \| Bicameral \| Upper chamber \| Other \| 02 Nov 2022 \| 03 Nov 2022 \| 30 Nov 2027
- United Arab Emirates \| Federal National Council \| Unicameral \| Other \| 07 Oct 2023 \| 06 Nov 2023 \| 31 Oct 2027

### No longer listed

- No longer listed by IPU\: Syrian Arab Republic \| People\'s Assembly \| Unicameral \| Indirectly elected \| 05 Oct 2025 \| 12 Jul 2026 \| 30 Mar 2030\, was 30 Mar 2030

## Carter Center

- Download: ok; HTTP 200; 154274 bytes, 1 attempts, 269 ms; pages 1 of 1 ok, 0 failed, stop complete; url https\:\/\/www\.cartercenter\.org\/programs\/democracy\/elections\-observed\/
- Parse: parser 2\.0; 61 units (14 parsed, 0 partial, 46 unparsed, 1 ignored); 19 claims; relevance 0 in or after the window, 0 unknown, 46 before it; 18 ms
- Ignored: footnote 1
- Coverage: all: 1 pages, 61 units, ok
- Snapshot: promoted; fallback no; served 65a8d2389460383e9571eff73b4af8885aeb6b29aecf74ef66f783aa4fffe6cb, fetched 2026-12-02T00:16:03.314767Z; baseline units 61; comparable yes
- Match: 0 of 0 eligible matched, 0 unmatched, 0 fresh peers, informative no

### Reasons

No reasons.

## EEAS

- Download: ok; HTTP 200; 184404 bytes, 1 attempts, 398 ms; pages 1 of 1 ok, 0 failed, stop complete; url https\:\/\/www\.eeas\.europa\.eu\/eeas\/eu\-election\-observation\-missions\-1\_en
- Parse: parser 2\.0; 34 units (24 parsed, 0 partial, 0 unparsed, 10 ignored); 24 claims; relevance 0 in or after the window, 0 unknown, 0 before it; 25 ms
- Ignored: empty\_cell 6, year\_heading 4
- Coverage: all: 1 pages, 34 units, ok
- Snapshot: promoted; fallback no; served 9cf7f6a2113cc37c40efac39aaabee87128fb0fc1c3bf523034cf651184a807a, fetched 2026-12-02T00:16:03.946171Z; baseline units 34; comparable yes
- Match: 1 of 1 eligible matched, 0 unmatched, 4 fresh peers, informative no

### Reasons

No reasons.

## Attention items

| Kind | Source | Date | Text |
| --- | --- | --- | --- |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Michigan\, Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> District of Columbia\, Mayor and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Florida \> Governor\, Lieutenant Governor\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Illinois\, Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Minnesota \> Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Georgia\, Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Texas \> Governor\, Lieutenant Governor\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Rhode Island\, Governor\, Lieutenant Governor\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> South Carolina\, Governor\, Lieutenant Governor\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> New Mexico\, Governor\, Lieutenant Governor\, and Secretary of State |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Ohio\, Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Iowa\, Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> New York\, Governor\, Lieutenant Governor\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Oklahoma\, Governor\, Lieutenant Governor\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> California \> Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Wisconsin\, Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Arizona\, Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Massachusetts\, Governor\, Lieutenant Governor\, Secretary of the Commonwealth\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Maryland\, Governor\, Lieutenant Governor\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Vermont\, Governor\, Lieutenant Governor\, and ballot measure |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Alabama\, Governor\, Lieutenant Governor\, Secretary of State\, Attorney General\, ballot measures\, and local elections |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Arkansas\, Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Nevada \> Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> South Dakota\, Governor\, Lieutenant Governor\, Secretary of State\, Attorney General\, and ballot measure |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Colorado\, Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Connecticut\, Governor\, Lieutenant Governor\, Secretary of the State\, Attorney General\, Comptroller\, and Treasurer |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Kansas\, Governor\, Lieutenant Governor\, Secretary of State\, Attorney General\, and ballot measure |
| partial\_unit | Wikipedia | 2026-11-15 | 15–16 November\: Italy\, Chieti\, by\-election |
| provisional\_change | ElectionGuide | 2026-11-28 | Palestine\: Palestinian Legislative Council \(2026\-11\-28 \(d\) to 2026\-11\-28 \(d\)\)\, from an incomplete fetch |
| provisional\_change | ElectionGuide | 2026-11-29 | Switzerland\: Referendum \(2026\-11\-29 \(d\) to 2026\-11\-29 \(d\)\)\, from an incomplete fetch |
| provisional\_change | ElectionGuide | 2026-11-30 | Bahrain\: Bahraini Council of Representatives \(2026\-11\-30 \(t\) to 2026\-11\-30 \(t\)\)\, from an incomplete fetch |
| disappeared\_unit | ElectionGuide | 2026-12-31 | No longer listed by ElectionGuide\: Somalia \| Somali Presidency \| 2026\-12\-31 \(t\) \| 2026\-12\-31 \(t\) \| Date not confirmed \| No\, was 2026\-12\-31 \(t\) to 2026\-12\-31 \(t\) |
| provisional\_change | ElectionGuide | 2027-01-16 | Nigeria\: Nigerian Presidency \(2027\-01\-16 \(d\) to 2027\-01\-16 \(d\)\)\, from an incomplete fetch |
| provisional\_change | ElectionGuide | 2027-01-27 | Kyrgyzstan\: Kyrgyz Presidency \(2027\-01\-27 \(d\) to 2027\-01\-27 \(d\)\)\, from an incomplete fetch |
| partial\_unit | Wikipedia | 2027-06-06 | 6 June\: \> Mexico\, state elections |
| partial\_unit | Wikipedia | 2027-10-01 | 5 October \> 2027 Manitoba general election |
| partial\_unit | Wikipedia | 2027-10-01 | 5 October \> 2027 Northwest Territories general election |
| partial\_unit | Wikipedia | 2027-11-02 | 2 November\: United States\, off\-year elections |
| disappeared\_unit | IPU | 2030-03-30 | No longer listed by IPU\: Syrian Arab Republic \| People\'s Assembly \| Unicameral \| Indirectly elected \| 05 Oct 2025 \| 12 Jul 2026 \| 30 Mar 2030\, was 30 Mar 2030 |
| unparsed\_unit | Wikipedia |  | 3 November\: United States\, midterm elections \> Minnesota \> Hennepin County\, County Attorney |
| unparsed\_unit | Wikipedia |  | 13 March\: 2027 New South Wales state election |
| undated\_listing | Wikipedia |  | Lesotho\: Parliament \(2027\)\, date not given |
| unparsed\_unit | Wikipedia |  | 18 April\: \> 2027 Schleswig\-Holstein state election |
| unparsed\_unit | Wikipedia |  | 23 May\: \> 2027 Spanish local elections \> 2027 Zaragoza municipal election |
| undated\_listing | NDI |  | Haiti\: 2026 Haiti General Election \(Phase 1\) \(Date TBD\) \(2026\)\, date not given |
| undated\_listing | Wikipedia |  | Cameroon\: Parliament \(2027\)\, date not given |
| unparsed\_unit | Wikipedia |  | 17 March\: 2027 Dutch provincial elections |
| undated\_listing | OSCE\/ODIHR |  | Bulgaria\: Local Elections \(2027\)\, date not given |
| undated\_listing | OSCE\/ODIHR |  | Italy\: Parliamentary Elections \(2027\)\, date not given |
| unparsed\_unit | Wikipedia |  | 2027 Goa Legislative Assembly election |
| unparsed\_unit | Wikipedia |  | 2027 Tyrolean state election |
| unparsed\_unit | IPU |  | United Arab Emirates \| Federal National Council \| Unicameral \| Other \| 07 Oct 2023 \| 06 Nov 2023 \| 31 Oct 2027 |
| unparsed\_unit | Wikipedia |  | 23 May\: \> 2027 Spanish regional elections \> 2027 Madrilenian regional election |
| undated\_listing | Wikipedia |  | Papua New Guinea\: Parliament \(2027\)\, date not given |
| unparsed\_unit | Wikipedia |  | 23 May\: \> 2027 Spanish regional elections |
| unparsed\_unit | Wikipedia |  | 23 May\: \> 2027 Spanish regional elections \> 2027 Riojan regional election |
| unparsed\_unit | Wikipedia |  | 7 May\: 2027 United Kingdom local elections \> 2027 Northern Ireland Assembly election |
| unresolved\_evidence | EEAS |  | Peru\: EU election observation mission \(2026\) |
| unparsed\_unit | Wikipedia |  | 23 May\: \> 2027 Spanish local elections |
| unparsed\_unit | Wikipedia |  | 23 May\: \> 2027 Spanish regional elections \> 2027 Valencian regional election |
| unparsed\_unit | Wikipedia |  | 23 May\: \> 2027 Spanish regional elections \> 2027 Asturian regional election |
| unparsed\_unit | Wikipedia |  | 3 November\: United States\, midterm elections \> Indiana\, Secretary of State |
| undated\_listing | Wikipedia |  | Italy\: Chamber of Deputies \(2027\)\, date not given |
| undated\_listing | Wikipedia |  | India\: Municipal Corporation \(2026\)\, date not given |
| undated\_listing | Wikipedia |  | Libya\: President \(2027\)\, date not given |
| undated\_listing | Wikipedia |  | Equatorial Guinea\: Parliament \(2027\)\, date not given |
| undated\_listing | OSCE\/ODIHR |  | Slovenia\: Presidential Election \(2027\)\, date not given |
| undated\_listing | Wikipedia |  | Bahrain\: Parliament \(2027\)\, date not given |
| unparsed\_unit | Wikipedia |  | 7 May\: 2027 United Kingdom local elections \> 2027 Welsh local elections |
| undated\_listing | Wikipedia |  | Poland\: Sejm \(2027\)\, date not given |
| undated\_listing | Wikipedia |  | Dominica\: Parliament \(2027\)\, date not given |
| undated\_listing | Wikipedia |  | Saint Kitts and Nevis\: Parliament \(2027\)\, date not given |
| undated\_listing | Wikipedia |  | Tunisia\: Parliament \(2027\)\, date not given |
| unparsed\_unit | Wikipedia |  | 2027 Uttarakhand Legislative Assembly election |
| unparsed\_unit | Wikipedia |  | 23 May\: \> 2027 Spanish regional elections \> 2027 Canarian regional election |
| unresolved\_evidence | EEAS |  | Sao Tome and Principe\: EU election observation mission \(2026\) |
| undated\_listing | Wikipedia |  | Republic of the Congo\: Parliament \(2027\)\, date not given |
| unparsed\_unit | Wikipedia |  | 7 May\: 2027 United Kingdom local elections \> 2027 Scottish local elections |
| undated\_listing | EISA |  | Western Sahara\: Sahrawi legislative election \(2026\)\, date not given |
| unparsed\_unit | Wikipedia |  | 23 May\: \> 2027 Spanish local elections \> 2027 Valencia municipal election |
| undated\_listing | Wikipedia |  | United Arab Emirates\: Parliament \(2027\)\, date not given |
| undated\_listing | EISA |  | Somaliland\: House of Elders \(Guitr\) \(2028\)\, date not given |
| undated\_listing | Wikipedia |  | Italy\: Senate \(2027\)\, date not given |
| undated\_listing | EISA |  | Somaliland\: House of Representatives \(2028\)\, date not given |
| unparsed\_unit | Wikipedia |  | 23 May\: \> 2027 Spanish local elections \> 2027 Madrid municipal election |
| unparsed\_unit | Wikipedia |  | 26 September\: 2027 Lower Saxony state election |
| unparsed\_unit | Wikipedia |  | 23 May\: \> 2027 Spanish regional elections \> 2027 Murcian regional election |
| unparsed\_unit | Wikipedia |  | 6 December Northern Cyprus\, Assembly of the Republic |
| unparsed\_unit | IPU |  | Lesotho \| Senate \| Bicameral \| Upper chamber \| Other \| 02 Nov 2022 \| 03 Nov 2022 \| 30 Nov 2027 |
| unparsed\_unit | Wikipedia |  | 7 May\: 2027 United Kingdom local elections \> 2027 Northern Ireland local elections |
| unparsed\_unit | Wikipedia |  | 2027 Manipur Legislative Assembly election |
| unparsed\_unit | Wikipedia |  | 2027 Prince Edward Island general election |
| unparsed\_unit | Wikipedia |  | 2027 Uttar Pradesh Legislative Assembly election |
| unparsed\_unit | Wikipedia |  | 2027 Sicilian regional election |
| unparsed\_unit | Wikipedia |  | 2027 Italian local elections |
| unparsed\_unit | Wikipedia |  | 30 May\: 2027 Bremen state election |
| unparsed\_unit | Wikipedia |  | 2027 Argentine provincial elections |
| unparsed\_unit | Wikipedia |  | 23 May\: \> 2027 Spanish regional elections \> 2027 Balearic regional election |
| unparsed\_unit | IPU |  | Burkina Faso \| People\'s Legislative Assembly \| Unicameral \| Other \| 27 Mar 2026 \| 27 Mar 2026 \| 31 Jul 2029 |
| unparsed\_unit | Wikipedia |  | 23 May\: \> 2027 Spanish regional elections \> 2027 Navarrese regional election |
| unresolved\_evidence | EEAS |  | Zambia\: EU election observation mission \(2026\) |
| unparsed\_unit | Wikipedia |  | 23 May\: \> 2027 Spanish regional elections \> 2027 Cantabrian regional election |
| unresolved\_evidence | EEAS |  | Bangladesh\: EU election observation mission \(2026\) |
| undated\_listing | Wikipedia |  | Madagascar\: President \(2027\)\, date not given |
| undated\_listing | OSCE\/ODIHR |  | Montenegro\: Parliamentary Elections \(2027\)\, date not given |
| unparsed\_unit | Wikipedia |  | 2027 Gujarat Legislative Assembly election |
| unparsed\_unit | Wikipedia |  | 17 October\: 2027 Ålandic legislative election |
| unparsed\_unit | Wikipedia |  | 2027 Himachal Pradesh Legislative Assembly election |
| unparsed\_unit | Wikipedia |  | 25 April\: 2027 North Rhine\-Westphalia state election |
| unparsed\_unit | Wikipedia |  | 23 May\: \> 2027 Spanish regional elections \> 2027 Castilian\-Manchegan regional election |
| undated\_listing | OSCE\/ODIHR |  | Greece\: Parliamentary Elections \(2027\)\, date not given |
| undated\_listing | Wikipedia |  | Poland\: Senate \(2027\)\, date not given |
| unparsed\_unit | Wikipedia |  | 2027 Alberta general election |
| unparsed\_unit | Wikipedia |  | 23 May\: \> 2027 Spanish local elections \> 2027 Barcelona municipal election |
| unparsed\_unit | Wikipedia |  | 7 May\: 2027 United Kingdom local elections |
| unparsed\_unit | Wikipedia |  | 2027 Punjab Legislative Assembly election |
| unparsed\_unit | Wikipedia |  | 23 May\: \> 2027 Spanish local elections \> 2027 Seville municipal election |
| undated\_listing | OSCE\/ODIHR |  | Tajikistan\: Presidential Election \(2027\)\, date not given |
| unresolved\_evidence | EEAS |  | Colombia\: EU election observation mission \(2026\) |
| unparsed\_unit | Wikipedia |  | 2027 Upper Austrian state election |
| unparsed\_unit | IPU |  | Benin \| Senate \| Bicameral \| Upper chamber \| Other \| 30 Jul 2026 \| 30 Jul 2026 \| 30 Jul 2031 |
| unparsed\_unit | Wikipedia |  | 7 March\: 2027 Lithuanian municipal elections |
| unparsed\_unit | Wikipedia |  | 18 April\: \> 2027 Saarland state election |
| undated\_listing | Wikipedia |  | Libya\: Parliament \(2027\)\, date not given |
| undated\_listing | OSCE\/ODIHR |  | Poland\: Parliamentary Elections \(2027\)\, date not given |
| partial\_unit | A\-WEB | 2026-01-24 | Pakistan \| 2026 Gilgit Baltistan Assembly Election \| 24 Jan 2026 |
| partial\_unit | Wikipedia | 2026-02-23 | 23 February\: Canada\, Quebec\, Chicoutimi\, by\-election |
| partial\_unit | Wikipedia | 2026-03-03 | 3–8 March\: Iran\, Supreme Leader |
| partial\_unit | Wikipedia | 2026-03-07 | 7 March\: Australia\, Northern Territory\, Nightcliff by\-election |
| partial\_unit | Wikipedia | 2026-03-08 | 8 March\: \> Switzerland \> Nidwalden\, Landrat |
| partial\_unit | Wikipedia | 2026-03-22 | 22–23 March\: Italy \> Rovigo\, by\-election |
| partial\_unit | Wikipedia | 2026-03-22 | 22–23 March\: Italy \> Selvazzano Dentro\, by\-election |
| partial\_unit | Wikipedia | 2026-04-07 | 7 April\: United States \> Wisconsin \> Supreme Court |
| partial\_unit | Wikipedia | 2026-04-09 | 9 April\: \> New Zealand\, Ōtara\-Papatoetoe\, by\-election |
| partial\_unit | Wikipedia | 2026-05-12 | 12 May\: \> United States \> West Virginia\, Supreme Court of Appeals |
| partial\_unit | Wikipedia | 2026-05-16 | 16 May\: \> Australia\, Queensland\, Stafford by\-election |
| partial\_unit | Wikipedia | 2026-05-19 | 19 May\: United States \> Georgia \> Supreme Court |
| partial\_unit | Wikipedia | 2026-05-19 | 19 May\: United States \> Georgia \> Court of Appeals |
| partial\_unit | Wikipedia | 2026-06-02 | 2 June\: United States \> California \> Los Angeles\, Mayor \(1st round\)\, City Attorney \(1st round\)\, City Controller\, and City Council \(1st round\) |
| partial\_unit | Wikipedia | 2026-06-02 | 2 June\: United States \> California \> Los Angeles County\, Board of Supervisors\, Sheriff \(1st round\)\, and Assessor |
| partial\_unit | Wikipedia | 2026-06-14 | 14 June\: Switzerland \> Glarus\, Landrat |
| partial\_unit | Wikipedia | 2026-06-16 | 16 June\: United States \> District of Columbia\, at\-large\, special election |
| partial\_unit | Wikipedia | 2026-06-23 | 23 June\: \> Canada\, Nova Scotia\, Chéticamp\-Margarees\-Pleasant Bay\, by\-election |
| partial\_unit | Wikipedia | 2026-07-13 | 13 July\: Canada\, Prince Edward Island\, Cornwall\-Meadowbank\, by\-election |
| partial\_unit | Wikipedia | 2026-07-21 | 21 July\: \> Canada\, Manitoba\, The Pas\-Kameesak\, by\-election |
| partial\_unit | Wikipedia | 2026-08-06 | 6 August\: United States\, Tennessee \> Supreme Court\, retention elections |
| partial\_unit | Wikipedia | 2026-08-21 | 21 August\: New Zealand\, Greater Wellington\, Wairarapa\, by\-election |
| partial\_unit | Wikipedia | 2026-08-29 | 29 August\: \> Australia\, Western Australia\, Secret Harbour by\-election |
| partial\_unit | Wikipedia | 2026-08-31 | 31 August\: Canada \> Chicoutimi—Le Fjord\, by\-election |
| partial\_unit | Wikipedia | 2026-08-31 | 31 August\: Canada \> Beaches—East York\, by\-election |
| partial\_unit | Wikipedia | 2026-08-31 | 31 August\: Canada \> North Vancouver—Capilano\, by\-election |
| partial\_unit | Wikipedia | 2026-09-03 | 3 September\: Canada\, Ontario \> Scarborough Southwest\, by\-election |
| partial\_unit | Wikipedia | 2026-09-03 | 3 September\: Canada\, Ontario \> Hamilton East—Stoney Creek\, by\-election |
| partial\_unit | Wikipedia | 2026-09-03 | 3 September\: Canada\, Ontario \> York—Simcoe\, by\-election |
| partial\_unit | Wikipedia | 2026-09-12 | 12 September\: Australia\, Northern Territory\, Mulka\, by\-election |
| partial\_unit | NDI | 2026-09-14 | 2026 Philippines \(BARMM\) Parliamentary Elections \| September 14\, 2026 \(ALL DAY\) \| Parliamentary |
| partial\_unit | Wikipedia | 2026-09-14 | 14 September\: \> Canada\, Alberta\, Calgary\-Shaw\, by\-election |
| partial\_unit | Wikipedia | 2026-09-27 | 27–28 September\: Italy\, Reggio Calabria\, by\-election |
| unparsed\_unit | EISA |  | Libya \(from the row above\) \| House of Representatives \| Postponed from April 2026 |
| unparsed\_unit | Wikipedia |  | 19 May\: United States \> Oregon \> Commissioner of Labor |
| unparsed\_unit | A\-WEB |  | Ghana \| 2026 The Presidential Primaries \| 31 Jan 2026 |
| unparsed\_unit | Wikipedia |  | January\: Indonesia\, Vice President |
| unparsed\_unit | EISA |  | Libya \| Presidential \| Postponed from April 2026 |
| unparsed\_unit | Wikipedia |  | 16 July\: United Kingdom\, Norfolk\, police and crime commissioner by\-election |
| unparsed\_unit | Wikipedia |  | April and October\: India\, Rajya Sabha |
| unparsed\_unit | Wikipedia |  | 3 April\: Myanmar\, Vice President |
