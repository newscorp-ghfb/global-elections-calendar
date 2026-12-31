# Elections calendar health

- Generated: 2026-12-31T00:13:18.118671Z
- Outcome: published
- Verdict: red
- Severity: error
- Data as of: 2026-12-21T00:13:41.748228Z
- Feed: 340123 bytes of a 524288 byte budget

## Run

No run reasons.

## Sources

| Source | Severity | Acceptance | Served data fetched | Open reasons |
| --- | --- | --- | --- | --- |
| ElectionGuide | warning | promoted | 2026-12-31T00:13:19.900529Z | 0 (+1 known) |
| OSCE\/ODIHR | error | fallback | 2026-12-21T00:13:41.748228Z | 2 |
| Wikipedia | warning | promoted | 2026-12-31T00:13:19.583726Z | 0 (+2 known) |
| NDI | warning | promoted | 2026-12-31T00:13:20.098392Z | 0 (+1 known) |
| A\-WEB | warning | promoted | 2026-12-31T00:13:20.318765Z | 0 (+2 known) |
| EISA | warning | promoted | 2026-12-31T00:13:23.443173Z | 0 (+1 known) |
| IPU | warning | promoted | 2026-12-31T00:13:21.126424Z | 0 (+1 known) |
| Carter Center | ok | promoted | 2026-12-31T00:13:21.688925Z | 0 |
| EEAS | ok | promoted | 2026-12-31T00:13:21.701717Z | 0 |

## ElectionGuide

- Download: ok; HTTP 200; 1001018 bytes, 3 attempts, 2849 ms; pages 3 of 3 ok, 0 failed, stop complete; url https\:\/\/www\.electionguide\.org\/elections\/type\/upcoming\/
- Parse: parser 2\.0; 363 units (259 parsed, 2 partial, 1 unparsed, 101 ignored); 261 claims; relevance 2 in or after the window, 0 unknown, 1 before it; 375 ms
- Ignored: duplicate 101
- Coverage: all: 3 pages, 363 units, ok
- Snapshot: promoted; fallback no; served 02bb47c3fb01821d1930ef91e3746054e2fccf9732220346bbd7440d369737de, fetched 2026-12-31T00:13:19.900529Z; baseline units 364; comparable yes
- Match: 29 of 37 eligible matched, 8 unmatched, 6 fresh peers, informative yes

### Reasons

- **info** units\_disappeared: listed events no longer listed\: 1
- **warning** partial\_relevant: relevant units partly parsed\: 2 — known: all of these units were in the last served data, so the run is not red for it

### No longer listed

- No longer listed by ElectionGuide\: South Sudan \| South Sudanese Council of States \| 2027\-02\-11 \(d\) \| 2027\-02\-11 \(d\) \| Date not confirmed \| No\, was 2027\-02\-11 \(d\) to 2027\-02\-11 \(d\)

## OSCE\/ODIHR

- Download: http\_error; HTTP 403; 5237 bytes, 1 attempts, 276 ms; pages 0 of 1 ok, 1 failed, stop complete; error HTTP 403; url https\:\/\/odihr\.osce\.org\/odihr\/elections
- Parse: parser 2\.0; 0 units (0 parsed, 0 partial, 0 unparsed, 0 ignored); 0 claims; relevance 0 in or after the window, 0 unknown, 0 before it; 0 ms
- Ignored: none
- Coverage: all: 1 pages, 0 units, http\_error
- Snapshot: fallback; fallback yes; served 049cc477349da7c9038638c4ba915e464ef84742b9f8d263af044ddcaf0d148a, fetched 2026-12-21T00:13:41.748228Z; baseline units 634; comparable yes
- Match: 4 of 4 eligible matched, 0 unmatched, 5 fresh peers, informative no

### Reasons

- **error** http\_error: elections — to acknowledge: scope {stage: fetch, year: null, page: elections}
- **warning** fallback\_stale: serving data fetched 2026\-12\-21T00\:13\:41\.748228Z — cannot be acknowledged

## Wikipedia

- Download: ok; HTTP 200; 614899 bytes, 4 attempts, 1451 ms; pages 4 of 4 ok, 0 failed, stop complete; url https\:\/\/en\.wikipedia\.org\/w\/api\.php\?action\=parse\&page\=2026\_national\_electoral\_calendar\&prop\=text\%7Crevid\&format\=json\&formatversion\=2\&maxlag\=5\&disabletoc\=1
- Parse: parser 2\.0; 788 units (555 parsed, 77 partial, 24 unparsed, 132 ignored); 695 claims; relevance 65 in or after the window, 36 unknown, 0 before it; 433 ms
- Ignored: container\_item 132
- Coverage: 2026: 2 pages, 648 units, ok; 2027: 2 pages, 140 units, ok
- Snapshot: promoted; fallback no; served 30c10b3a2498ee1db9516636d64d008189a1bd370d3c821699617cc3ab3c3384, fetched 2026-12-31T00:13:19.583726Z; baseline units 789; comparable yes
- Match: 29 of 47 eligible matched, 18 unmatched, 7 fresh peers, informative yes

### Reasons

- **warning** unparsed\_relevant: relevant units unparsed\: 24 — known: all of these units were in the last served data, so the run is not red for it
- **warning** partial\_relevant: relevant units partly parsed\: 77 — known: all of these units were in the last served data, so the run is not red for it

### Unparsed samples

- 3 April\: Myanmar\, Vice President
- 11 December\: Indonesia\, Vice President
- 23 December\: Philippines\, Vice President
- April and October\: India\, Council of States
- May\-June\: Albania\, President

## NDI

- Download: ok; HTTP 200; 338634 bytes, 2 attempts, 1179 ms; pages 2 of 2 ok, 0 failed, stop complete; url https\:\/\/www\.ndi\.org\/elections\-calendar\?page\=0
- Parse: parser 2\.0; 32 units (31 parsed, 1 partial, 0 unparsed, 0 ignored); 32 claims; relevance 0 in or after the window, 1 unknown, 0 before it; 162 ms
- Ignored: none
- Coverage: all: 2 pages, 32 units, ok
- Snapshot: promoted; fallback no; served 10b09de46fd96eabb6b47f777cace757b8e8f5111ba4d545d34dd29f4e0d5006, fetched 2026-12-31T00:13:20.098392Z; baseline units 32; comparable yes
- Match: 2 of 3 eligible matched, 1 unmatched, 6 fresh peers, informative no

### Reasons

- **warning** partial\_relevant: relevant units partly parsed\: 1 — known: all of these units were in the last served data, so the run is not red for it

## A\-WEB

- Download: ok; HTTP 200; 55631 bytes, 1 attempts, 622 ms; pages 1 of 1 ok, 0 failed, stop complete; url https\:\/\/www\.aweb\.org\/eng\/bbs\/B0000007\/list\.do\?menuNo\=300052\&option\=all
- Parse: parser 2\.0; 47 units (44 parsed, 2 partial, 1 unparsed, 0 ignored); 46 claims; relevance 1 in or after the window, 2 unknown, 0 before it; 30 ms
- Ignored: none
- Coverage: all: 1 pages, 47 units, ok
- Snapshot: promoted; fallback no; served 0ad7bcbb35b862f52f3a90b4e7bc4a4c5835e150c1396616747a6e863e1d33a2, fetched 2026-12-31T00:13:20.318765Z; baseline units 47; comparable yes
- Match: 5 of 6 eligible matched, 1 unmatched, 6 fresh peers, informative yes

### Reasons

- **warning** unparsed\_relevant: relevant units unparsed\: 1 — known: all of these units were in the last served data, so the run is not red for it
- **warning** partial\_relevant: relevant units partly parsed\: 2 — known: all of these units were in the last served data, so the run is not red for it

### Unparsed samples

- Ghana \| 2026 The Presidential Primaries \| 31 Jan 2026

## EISA

- Download: not\_published\_yet; HTTP 200; 464520 bytes, 2 attempts, 3619 ms; pages 2 of 2 ok, 0 failed, stop complete; url https\:\/\/www\.eisa\.org\/election\-calendar\/
- Parse: parser 2\.0; 22 units (20 parsed, 0 partial, 2 unparsed, 0 ignored); 25 claims; relevance 0 in or after the window, 2 unknown, 0 before it; 91 ms
- Ignored: none
- Coverage: 2026: 1 pages, 22 units, ok; all: 1 pages, 0 units, ok
- Snapshot: promoted; fallback no; served b5dc64eb82697dc61b7943eeac913545249e025a77c60d53cb6fb9315e6ed94a, fetched 2026-12-31T00:13:23.443173Z; baseline units 22; comparable yes
- Match: 2 of 4 eligible matched, 2 unmatched, 6 fresh peers, informative no

### Reasons

- **info** not\_published\_yet: no heading \'eisa african election calendar 2027\'
- **warning** unparsed\_relevant: relevant units unparsed\: 2 — known: all of these units were in the last served data, so the run is not red for it

### Unparsed samples

- Libya \| Presidential \| Postponed from April 2026
- Libya \(from the row above\) \| House of Representatives \| Postponed from April 2026

## IPU

- Download: ok; HTTP 200; 410011 bytes, 1 attempts, 273 ms; pages 1 of 1 ok, 0 failed, stop complete; url https\:\/\/data\.ipu\.org\/elections\/
- Parse: parser 2\.0; 279 units (235 parsed, 0 partial, 4 unparsed, 40 ignored); 235 claims; relevance 4 in or after the window, 0 unknown, 0 before it; 243 ms
- Ignored: appointed\_chamber 28, inactive\_chamber 7, no\_expected\_date 5
- Coverage: all: 1 pages, 279 units, ok
- Snapshot: promoted; fallback no; served 032f99f3ed4a22aaaf406698a69451f7ac04293a4db7349e4b9c0a2037742949, fetched 2026-12-31T00:13:21.126424Z; baseline units 279; comparable yes
- Match: 7 of 9 eligible matched, 2 unmatched, 6 fresh peers, informative yes

### Reasons

- **warning** unparsed\_relevant: relevant units unparsed\: 4 — known: all of these units were in the last served data, so the run is not red for it

### Unparsed samples

- Benin \| Senate \| Bicameral \| Upper chamber \| Other \| 30 Jul 2026 \| 30 Jul 2026 \| 30 Jul 2031
- Burkina Faso \| People\'s Legislative Assembly \| Unicameral \| Other \| 27 Mar 2026 \| 27 Mar 2026 \| 31 Jul 2029
- Lesotho \| Senate \| Bicameral \| Upper chamber \| Other \| 02 Nov 2022 \| 03 Nov 2022 \| 30 Nov 2027
- United Arab Emirates \| Federal National Council \| Unicameral \| Other \| 07 Oct 2023 \| 06 Nov 2023 \| 31 Oct 2027

## Carter Center

- Download: ok; HTTP 200; 154350 bytes, 1 attempts, 738 ms; pages 1 of 1 ok, 0 failed, stop complete; url https\:\/\/www\.cartercenter\.org\/programs\/democracy\/elections\-observed\/
- Parse: parser 2\.0; 61 units (14 parsed, 0 partial, 46 unparsed, 1 ignored); 19 claims; relevance 0 in or after the window, 0 unknown, 46 before it; 31 ms
- Ignored: footnote 1
- Coverage: all: 1 pages, 61 units, ok
- Snapshot: promoted; fallback no; served 65a8d2389460383e9571eff73b4af8885aeb6b29aecf74ef66f783aa4fffe6cb, fetched 2026-12-31T00:13:21.688925Z; baseline units 61; comparable yes
- Match: 0 of 0 eligible matched, 0 unmatched, 0 fresh peers, informative no

### Reasons

No reasons.

## EEAS

- Download: ok; HTTP 200; 184618 bytes, 1 attempts, 211 ms; pages 1 of 1 ok, 0 failed, stop complete; url https\:\/\/www\.eeas\.europa\.eu\/eeas\/eu\-election\-observation\-missions\-1\_en
- Parse: parser 2\.0; 34 units (24 parsed, 0 partial, 0 unparsed, 10 ignored); 24 claims; relevance 0 in or after the window, 0 unknown, 0 before it; 40 ms
- Ignored: empty\_cell 6, year\_heading 4
- Coverage: all: 1 pages, 34 units, ok
- Snapshot: promoted; fallback no; served 9cf7f6a2113cc37c40efac39aaabee87128fb0fc1c3bf523034cf651184a807a, fetched 2026-12-31T00:13:21.701717Z; baseline units 34; comparable yes
- Match: 1 of 1 eligible matched, 0 unmatched, 6 fresh peers, informative no

### Reasons

No reasons.

## Attention items

| Kind | Source | Date | Text |
| --- | --- | --- | --- |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Florida \> Governor\, Lieutenant Governor\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Massachusetts\, Governor\, Lieutenant Governor\, Secretary of the Commonwealth\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Oklahoma\, Governor\, Lieutenant Governor\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Kansas\, Governor\, Lieutenant Governor\, Secretary of State\, Attorney General\, and ballot measure |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Wisconsin\, Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Connecticut\, Governor\, Lieutenant Governor\, Secretary of the State\, Attorney General\, Comptroller\, and Treasurer |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Alabama\, Governor\, Lieutenant Governor\, Secretary of State\, Attorney General\, ballot measures\, and local elections |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Arkansas\, Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Nevada \> Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> District of Columbia\, Mayor and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> South Dakota\, Governor\, Lieutenant Governor\, Secretary of State\, Attorney General\, and ballot measure |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Georgia\, Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> New York\, Governor\, Lieutenant Governor\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Iowa\, Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Rhode Island\, Governor\, Lieutenant Governor\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Minnesota \> Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Vermont\, Governor\, Lieutenant Governor\, and ballot measure |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> New Mexico\, Governor\, Lieutenant Governor\, and Secretary of State |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Illinois\, Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Arizona\, Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Ohio\, Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Colorado\, Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Maryland\, Governor\, Lieutenant Governor\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> South Carolina\, Governor\, Lieutenant Governor\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> California \> Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Texas \> Governor\, Lieutenant Governor\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Michigan\, Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections |
| partial\_unit | Wikipedia | 2026-11-15 | 15–16 November\: Italy\, Chieti\, by\-election |
| partial\_unit | Wikipedia | 2026-11-21 | 21 November\: Alderney\, States |
| partial\_unit | Wikipedia | 2026-11-25 | 25 November\: Sark\, Chief Pleas |
| partial\_unit | Wikipedia | 2026-12-15 | 15 December\, United States \> Wisconsin\, Waukesha County\, Executive\, special election |
| partial\_unit | Wikipedia | 2027-01-31 | 31 January\: Fukuoka Prefecture\, Kitakyūshū\, Mayor |
| disappeared\_unit | ElectionGuide | 2027-02-11 | No longer listed by ElectionGuide\: South Sudan \| South Sudanese Council of States \| 2027\-02\-11 \(d\) \| 2027\-02\-11 \(d\) \| Date not confirmed \| No\, was 2027\-02\-11 \(d\) to 2027\-02\-11 \(d\) |
| partial\_unit | A\-WEB | 2027-02-11 | South Suda \| Presidential and Parliamentary Elections \| 11 Feb 2027 |
| partial\_unit | Wikipedia | 2027-04-06 | 6 April\: United States \> Wisconsin\, Supreme Court |
| partial\_unit | ElectionGuide | 2027-05-06 | Northern Ireland \(part of the United Kingdom\) \| Northern Irish Assembly \| 2027\-05\-06 \(t\) \| 2027\-05\-06 \(t\) \| Date not confirmed \| No |
| partial\_unit | Wikipedia | 2027-06-06 | 6 June\: \> Mexico\, state elections |
| partial\_unit | ElectionGuide | 2027-07-27 | Saint Kitts and Nevis \| St Kitts and Nevis National Assembly \| 2027\-07\-27 \(t\) \| 2027\-10\-24 \(t\) \| Date not confirmed \| No |
| unresolved\_evidence | IPU | 2027-08-01 | Angola\: National Assembly \(31 Aug 2027\) |
| unresolved\_evidence | IPU | 2027-09-01 | Slovakia\: National Council \(30 Sep 2027\) |
| unresolved\_evidence | OSCE\/ODIHR | 2027-09-01 | Slovakia\: Parliamentary Elections \(Sep 2027\) |
| partial\_unit | Wikipedia | 2027-10-09 | 9 October\: United States\, Louisiana\, Governor\, Lieutenant Governor\, Secretary of State\, Attorney General\, Senate\, and House of Representatives |
| partial\_unit | Wikipedia | 2027-11-02 | 2 November\: United States\, off\-year elections \> Pennsylvania \> Supreme Court |
| partial\_unit | Wikipedia | 2027-11-02 | 2 November\: United States\, off\-year elections |
| partial\_unit | Wikipedia | 2027-11-02 | 2 November\: United States\, off\-year elections \> Mississippi\, Governor\, Lieutenant Governor\, Secretary of State\, Attorney General\, Senate\, and House of Representatives |
| partial\_unit | Wikipedia | 2027-11-02 | 2 November\: United States\, off\-year elections \> Kentucky\, Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| unparsed\_unit | Wikipedia |  | 2027 Sicilian regional election |
| undated\_listing | Wikipedia |  | Alberta\: Legislative Assembly \(on or before 18 October\) \(2027\)\, date not given |
| unparsed\_unit | Wikipedia |  | 2027 Italian local elections |
| partial\_unit | Wikipedia |  | Canary Islands\, Parliament \(no later than 27 June\) |
| undated\_listing | Wikipedia |  | Oman\: Parliament \(2027\)\, date not given |
| undated\_listing | OSCE\/ODIHR |  | Bulgaria\: Local Elections \(2027\)\, date not given |
| undated\_listing | OSCE\/ODIHR |  | Italy\: Parliamentary Elections \(2027\)\, date not given |
| undated\_listing | Wikipedia |  | Libya\: Parliament \(2027\)\, date not given |
| unparsed\_unit | Wikipedia |  | 17 October\: 2027 Ålandic legislative election |
| partial\_unit | Wikipedia |  | Alberta\, Legislative Assembly \(on or before 18 October\) |
| unparsed\_unit | Wikipedia |  | 3 November\: United States\, midterm elections \> Indiana\, Secretary of State |
| unparsed\_unit | Wikipedia |  | 2027 Goa Legislative Assembly election |
| undated\_listing | Wikipedia |  | Canary Islands\: Parliament \(no later than 27 June\) \(2027\)\, date not given |
| unresolved\_evidence | EEAS |  | Peru\: EU election observation mission \(2026\) |
| undated\_listing | Wikipedia |  | Prince Edward Island\: Legislative Assembly \(on or before 4 October\) \(2027\)\, date not given |
| unparsed\_unit | Wikipedia |  | 2027 Upper Austrian state election |
| unparsed\_unit | IPU |  | Lesotho \| Senate \| Bicameral \| Upper chamber \| Other \| 02 Nov 2022 \| 03 Nov 2022 \| 30 Nov 2027 |
| unparsed\_unit | Wikipedia |  | 2027 Uttarakhand Legislative Assembly election |
| unresolved\_evidence | EEAS |  | Sao Tome and Principe\: EU election observation mission \(2026\) |
| undated\_listing | Wikipedia |  | Libya\: President \(2027\)\, date not given |
| unparsed\_unit | Wikipedia |  | 2027 Uttar Pradesh Legislative Assembly election |
| undated\_listing | Wikipedia |  | Parry Sound—Muskoka\: federal by\-election \(on or before 19 July\) \(2027\)\, date not given |
| undated\_listing | EISA |  | Western Sahara\: Sahrawi legislative election \(2026\)\, date not given |
| unparsed\_unit | Wikipedia |  | 2027 Gujarat Legislative Assembly election |
| unparsed\_unit | Wikipedia |  | 20 November\: United States\, Northern Mariana Islands \> Attorney General \(2nd round\) |
| partial\_unit | Wikipedia |  | Parry Sound—Muskoka\, federal by\-election \(on or before 19 July\) |
| undated\_listing | EISA |  | Somaliland\: House of Elders \(Guitr\) \(2028\)\, date not given |
| partial\_unit | Wikipedia |  | Balearic Islands\, Parliament \(no later than 27 June\) |
| undated\_listing | Wikipedia |  | Somaliland\: Parliament \(2027\)\, date not given |
| unparsed\_unit | Wikipedia |  | 2027 Himachal Pradesh Legislative Assembly election |
| unparsed\_unit | Wikipedia |  | 2027 Manipur Legislative Assembly election |
| undated\_listing | Wikipedia |  | Valencian Community\: Les Corts \(no later than 27 June\) \(2027\)\, date not given |
| undated\_listing | EISA |  | Somaliland\: House of Representatives \(2028\)\, date not given |
| undated\_listing | Wikipedia |  | Balearic Islands\: Parliament \(no later than 27 June\) \(2027\)\, date not given |
| undated\_listing | Wikipedia |  | Saint Kitts and Nevis\: Parliament \(2027\)\, date not given |
| undated\_listing | Wikipedia |  | Republic of the Congo\: Parliament \(2027\)\, date not given |
| undated\_listing | Wikipedia |  | Bahrain\: Parliament \(2027\)\, date not given |
| unparsed\_unit | Wikipedia |  | 3 November\: United States\, midterm elections \> Minnesota \> Hennepin County\, County Attorney |
| unparsed\_unit | Wikipedia |  | 2027 Argentine provincial elections |
| unparsed\_unit | Wikipedia |  | 2027 Punjab Legislative Assembly election |
| unparsed\_unit | Wikipedia |  | 2027 Tyrolean state election |
| unparsed\_unit | IPU |  | Burkina Faso \| People\'s Legislative Assembly \| Unicameral \| Other \| 27 Mar 2026 \| 27 Mar 2026 \| 31 Jul 2029 |
| unresolved\_evidence | EEAS |  | Zambia\: EU election observation mission \(2026\) |
| unparsed\_unit | IPU |  | United Arab Emirates \| Federal National Council \| Unicameral \| Other \| 07 Oct 2023 \| 06 Nov 2023 \| 31 Oct 2027 |
| unresolved\_evidence | EEAS |  | Bangladesh\: EU election observation mission \(2026\) |
| unparsed\_unit | Wikipedia |  | 23 May\: Spain\, regional elections\, local elections \> Community of Madrid |
| unparsed\_unit | Wikipedia |  | 23 December\: Philippines\, Vice President |
| undated\_listing | Wikipedia |  | United Arab Emirates\: Parliament \(2027\)\, date not given |
| unresolved\_evidence | EEAS |  | Colombia\: EU election observation mission \(2026\) |
| partial\_unit | Wikipedia |  | Prince Edward Island\, Legislative Assembly \(on or before 4 October\) |
| undated\_listing | Wikipedia |  | Equatorial Guinea\: Parliament \(2027\)\, date not given |
| unparsed\_unit | IPU |  | Benin \| Senate \| Bicameral \| Upper chamber \| Other \| 30 Jul 2026 \| 30 Jul 2026 \| 30 Jul 2031 |
| undated\_listing | Wikipedia |  | Lesotho\: Parliament \(2027\)\, date not given |
| partial\_unit | Wikipedia |  | Valencian Community\, Les Corts \(no later than 27 June\) |
| unparsed\_unit | Wikipedia |  | 11 December\: Indonesia\, Vice President |
| undated\_listing | OSCE\/ODIHR |  | Poland\: Parliamentary Elections \(2027\)\, date not given |
| partial\_unit | A\-WEB | 2026-01-24 | Pakistan \| 2026 Gilgit Baltistan Assembly Election \| 24 Jan 2026 |
| partial\_unit | Wikipedia | 2026-02-23 | 23 February\: Canada\, Quebec\, Chicoutimi\, by\-election |
| partial\_unit | Wikipedia | 2026-03-03 | 3–8 March\: Iran\, Supreme Leader |
| partial\_unit | Wikipedia | 2026-03-07 | 7 March\: Australia\, Northern Territory\, Nightcliff by\-election |
| partial\_unit | Wikipedia | 2026-03-08 | 8 March\: \> Switzerland \> Nidwalden\, Landrat |
| partial\_unit | Wikipedia | 2026-03-22 | 22–23 March\: Italy \> Selvazzano Dentro\, by\-election |
| partial\_unit | Wikipedia | 2026-03-22 | 22–23 March\: Italy \> Rovigo\, by\-election |
| partial\_unit | Wikipedia | 2026-04-07 | 7 April\: United States \> Wisconsin \> Supreme Court |
| partial\_unit | Wikipedia | 2026-04-09 | 9 April\: \> New Zealand\, Ōtara\-Papatoetoe\, by\-election |
| partial\_unit | Wikipedia | 2026-05-12 | 12 May\: \> United States \> West Virginia\, Supreme Court of Appeals |
| partial\_unit | Wikipedia | 2026-05-16 | 16 May\: \> Australia\, Queensland\, Stafford by\-election |
| partial\_unit | Wikipedia | 2026-05-19 | 19 May\: United States \> Georgia \> Court of Appeals |
| partial\_unit | Wikipedia | 2026-05-19 | 19 May\: United States \> Georgia \> Supreme Court |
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
| partial\_unit | Wikipedia | 2026-08-31 | 31 August\: Canada \> Beaches—East York\, by\-election |
| partial\_unit | Wikipedia | 2026-08-31 | 31 August\: Canada \> Chicoutimi—Le Fjord\, by\-election |
| partial\_unit | Wikipedia | 2026-08-31 | 31 August\: Canada \> North Vancouver—Capilano\, by\-election |
| partial\_unit | Wikipedia | 2026-09-03 | 3 September\: Canada\, Ontario \> Hamilton East—Stoney Creek\, by\-election |
| partial\_unit | Wikipedia | 2026-09-03 | 3 September\: Canada\, Ontario \> York—Simcoe\, by\-election |
| partial\_unit | Wikipedia | 2026-09-03 | 3 September\: Canada\, Ontario \> Scarborough Southwest\, by\-election |
| partial\_unit | Wikipedia | 2026-09-12 | 12 September\: Australia\, Northern Territory\, Mulka\, by\-election |
| partial\_unit | NDI | 2026-09-14 | 2026 Philippines \(BARMM\) Parliamentary Elections \| September 14\, 2026 \(ALL DAY\) \| Parliamentary |
| partial\_unit | Wikipedia | 2026-09-14 | 14 September\: \> Canada\, Alberta\, Calgary\-Shaw\, by\-election |
| partial\_unit | Wikipedia | 2026-09-27 | 27–28 September\: Italy\, Reggio Calabria\, by\-election |
| unparsed\_unit | EISA |  | Libya \(from the row above\) \| House of Representatives \| Postponed from April 2026 |
| unparsed\_unit | Wikipedia |  | May\-June\: Albania\, President |
| unparsed\_unit | Wikipedia |  | 3 April\: Myanmar\, Vice President |
| unparsed\_unit | Wikipedia |  | 16 July\: United Kingdom\, Norfolk\, police and crime commissioner by\-election |
| unparsed\_unit | A\-WEB |  | Ghana \| 2026 The Presidential Primaries \| 31 Jan 2026 |
| unparsed\_unit | Wikipedia |  | April and October\: India\, Council of States |
| unparsed\_unit | EISA |  | Libya \| Presidential \| Postponed from April 2026 |
| unparsed\_unit | Wikipedia |  | 19 May\: United States \> Oregon \> Commissioner of Labor |
