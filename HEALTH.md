# Elections calendar health

- Generated: 2026-12-22T00:10:18.887995Z
- Outcome: published
- Verdict: red
- Severity: error
- Data as of: 2026-12-21T00:13:41.748228Z
- Feed: 334109 bytes of a 524288 byte budget

## Run

No run reasons.

## Sources

| Source | Severity | Acceptance | Served data fetched | Open reasons |
| --- | --- | --- | --- | --- |
| ElectionGuide | ok | promoted | 2026-12-22T00:10:19.926311Z | 0 |
| OSCE\/ODIHR | error | fallback | 2026-12-21T00:13:41.748228Z | 1 |
| Wikipedia | warning | promoted | 2026-12-22T00:10:19.808986Z | 2 |
| NDI | warning | promoted | 2026-12-22T00:10:20.603456Z | 0 (+1 known) |
| A\-WEB | warning | promoted | 2026-12-22T00:10:21.049675Z | 0 (+2 known) |
| EISA | warning | promoted | 2026-12-22T00:10:23.632014Z | 0 (+1 known) |
| IPU | warning | promoted | 2026-12-22T00:10:21.394221Z | 0 (+1 known) |
| Carter Center | ok | promoted | 2026-12-22T00:10:21.407599Z | 0 |
| EEAS | ok | promoted | 2026-12-22T00:10:22.016700Z | 0 |

## ElectionGuide

- Download: ok; HTTP 200; 912579 bytes, 3 attempts, 2536 ms; pages 3 of 3 ok, 0 failed, stop complete; url https\:\/\/www\.electionguide\.org\/elections\/type\/upcoming\/
- Parse: parser 2\.0; 328 units (227 parsed, 0 partial, 1 unparsed, 100 ignored); 227 claims; relevance 0 in or after the window, 0 unknown, 1 before it; 208 ms
- Ignored: duplicate 100
- Coverage: all: 3 pages, 328 units, ok
- Snapshot: promoted; fallback no; served 18902bd8038696bbe882c066ab123f2c944578725a5a89a0bfa67c9eb0aba957, fetched 2026-12-22T00:10:19.926311Z; baseline units 328; comparable yes
- Match: 28 of 37 eligible matched, 9 unmatched, 6 fresh peers, informative yes

### Reasons

- **info** count\_change: anticipated\: claims fell from 1 to 0\; accepted until 2026\-12\-28T15\:30\:00Z

## OSCE\/ODIHR

- Download: http\_error; HTTP 403; 5251 bytes, 1 attempts, 481 ms; pages 0 of 1 ok, 1 failed, stop complete; error HTTP 403; url https\:\/\/odihr\.osce\.org\/odihr\/elections
- Parse: parser 2\.0; 0 units (0 parsed, 0 partial, 0 unparsed, 0 ignored); 0 claims; relevance 0 in or after the window, 0 unknown, 0 before it; 0 ms
- Ignored: none
- Coverage: all: 1 pages, 0 units, http\_error
- Snapshot: fallback; fallback yes; served 049cc477349da7c9038638c4ba915e464ef84742b9f8d263af044ddcaf0d148a, fetched 2026-12-21T00:13:41.748228Z; baseline units 634; comparable yes
- Match: 4 of 4 eligible matched, 0 unmatched, 4 fresh peers, informative no

### Reasons

- **error** http\_error: elections — to acknowledge: scope {stage: fetch, year: null, page: elections}

## Wikipedia

- Download: ok; HTTP 200; 608874 bytes, 4 attempts, 721 ms; pages 4 of 4 ok, 0 failed, stop complete; url https\:\/\/en\.wikipedia\.org\/w\/api\.php\?action\=parse\&page\=2026\_national\_electoral\_calendar\&prop\=text\%7Crevid\&format\=json\&formatversion\=2\&maxlag\=5\&disabletoc\=1
- Parse: parser 2\.0; 784 units (550 parsed, 76 partial, 26 unparsed, 132 ignored); 689 claims; relevance 66 in or after the window, 36 unknown, 0 before it; 240 ms
- Ignored: container\_item 132
- Coverage: 2026: 2 pages, 649 units, ok; 2027: 2 pages, 135 units, ok
- Snapshot: promoted; fallback no; served 1463d558f3a932161cf82d61f9ba9e473b9097f0ab7c1189d00cafc1080b8a48, fetched 2026-12-22T00:10:19.808986Z; baseline units 728; comparable yes
- Match: 28 of 45 eligible matched, 17 unmatched, 7 fresh peers, informative yes

### Reasons

- **warning** unparsed\_relevant: relevant units unparsed\: 26 — acknowledge each unit by its full text (unit_text in attention_full.json)
- **warning** partial\_relevant: relevant units partly parsed\: 76 — acknowledge each unit by its full text (unit_text in attention_full.json)

### Unparsed samples

- 3 April\: Myanmar\, Vice President
- 11 December\: Indonesia\, Vice President
- 23 December\: Philippines\, Vice President
- April and October\: India\, Council of States
- May\-June\: Albania\, President

## NDI

- Download: ok; HTTP 200; 340820 bytes, 2 attempts, 1215 ms; pages 2 of 2 ok, 0 failed, stop complete; url https\:\/\/www\.ndi\.org\/elections\-calendar\?page\=0
- Parse: parser 2\.0; 33 units (32 parsed, 1 partial, 0 unparsed, 0 ignored); 33 claims; relevance 0 in or after the window, 1 unknown, 0 before it; 112 ms
- Ignored: none
- Coverage: all: 2 pages, 33 units, ok
- Snapshot: promoted; fallback no; served a95c7b1af9ecff42183e32701427b6669a3c1bd3a2696f801dff8bdc59a0f57b, fetched 2026-12-22T00:10:20.603456Z; baseline units 33; comparable yes
- Match: 2 of 3 eligible matched, 1 unmatched, 6 fresh peers, informative no

### Reasons

- **warning** partial\_relevant: relevant units partly parsed\: 1 — known: all of these units were in the last served data, so the run is not red for it

## A\-WEB

- Download: ok; HTTP 200; 49413 bytes, 1 attempts, 826 ms; pages 1 of 1 ok, 0 failed, stop complete; url https\:\/\/www\.aweb\.org\/eng\/bbs\/B0000007\/list\.do\?menuNo\=300052\&option\=all
- Parse: parser 2\.0; 31 units (29 parsed, 1 partial, 1 unparsed, 0 ignored); 30 claims; relevance 0 in or after the window, 2 unknown, 0 before it; 13 ms
- Ignored: none
- Coverage: 2026: 1 pages, 31 units, ok
- Snapshot: promoted; fallback no; served 51b1a954865410c6177cdd94c9d92e7e2efed8f287817e5d42d6c78eb46ee611, fetched 2026-12-22T00:10:21.049675Z; baseline units 31; comparable yes
- Match: 1 of 1 eligible matched, 0 unmatched, 6 fresh peers, informative no

### Reasons

- **warning** unparsed\_relevant: relevant units unparsed\: 1 — known: all of these units were in the last served data, so the run is not red for it
- **warning** partial\_relevant: relevant units partly parsed\: 1 — known: all of these units were in the last served data, so the run is not red for it

### Unparsed samples

- Ghana \| 2026 The Presidential Primaries \| 31 Jan 2026

## EISA

- Download: not\_published\_yet; HTTP 200; 531789 bytes, 2 attempts, 4015 ms; pages 2 of 2 ok, 0 failed, stop complete; url https\:\/\/www\.eisa\.org\/election\-calendar\/
- Parse: parser 2\.0; 22 units (20 parsed, 0 partial, 2 unparsed, 0 ignored); 25 claims; relevance 0 in or after the window, 2 unknown, 0 before it; 45 ms
- Ignored: none
- Coverage: 2026: 1 pages, 22 units, ok; all: 1 pages, 0 units, ok
- Snapshot: promoted; fallback no; served b5dc64eb82697dc61b7943eeac913545249e025a77c60d53cb6fb9315e6ed94a, fetched 2026-12-22T00:10:23.632014Z; baseline units 22; comparable yes
- Match: 2 of 4 eligible matched, 2 unmatched, 6 fresh peers, informative no

### Reasons

- **info** not\_published\_yet: no heading \'eisa african election calendar 2027\'
- **warning** unparsed\_relevant: relevant units unparsed\: 2 — known: all of these units were in the last served data, so the run is not red for it

### Unparsed samples

- Libya \| Presidential \| Postponed from April 2026
- Libya \(from the row above\) \| House of Representatives \| Postponed from April 2026

## IPU

- Download: ok; HTTP 200; 409687 bytes, 1 attempts, 317 ms; pages 1 of 1 ok, 0 failed, stop complete; url https\:\/\/data\.ipu\.org\/elections\/
- Parse: parser 2\.0; 279 units (234 parsed, 0 partial, 4 unparsed, 41 ignored); 234 claims; relevance 4 in or after the window, 0 unknown, 0 before it; 153 ms
- Ignored: appointed\_chamber 28, inactive\_chamber 7, no\_expected\_date 6
- Coverage: all: 1 pages, 279 units, ok
- Snapshot: promoted; fallback no; served 24a39d1c6b319b7f344d8fa914542881b9543c94d2d2bb737ef270a427a4d2e5, fetched 2026-12-22T00:10:21.394221Z; baseline units 279; comparable yes
- Match: 7 of 9 eligible matched, 2 unmatched, 6 fresh peers, informative yes

### Reasons

- **warning** unparsed\_relevant: relevant units unparsed\: 4 — known: all of these units were in the last served data, so the run is not red for it

### Unparsed samples

- Benin \| Senate \| Bicameral \| Upper chamber \| Other \| 30 Jul 2026 \| 30 Jul 2026 \| 30 Jul 2031
- Burkina Faso \| People\'s Legislative Assembly \| Unicameral \| Other \| 27 Mar 2026 \| 27 Mar 2026 \| 31 Jul 2029
- Lesotho \| Senate \| Bicameral \| Upper chamber \| Other \| 02 Nov 2022 \| 03 Nov 2022 \| 30 Nov 2027
- United Arab Emirates \| Federal National Council \| Unicameral \| Other \| 07 Oct 2023 \| 06 Nov 2023 \| 31 Oct 2027

## Carter Center

- Download: ok; HTTP 200; 154350 bytes, 1 attempts, 111 ms; pages 1 of 1 ok, 0 failed, stop complete; url https\:\/\/www\.cartercenter\.org\/programs\/democracy\/elections\-observed\/
- Parse: parser 2\.0; 61 units (14 parsed, 0 partial, 46 unparsed, 1 ignored); 19 claims; relevance 0 in or after the window, 0 unknown, 46 before it; 20 ms
- Ignored: footnote 1
- Coverage: all: 1 pages, 61 units, ok
- Snapshot: promoted; fallback no; served 65a8d2389460383e9571eff73b4af8885aeb6b29aecf74ef66f783aa4fffe6cb, fetched 2026-12-22T00:10:21.407599Z; baseline units 61; comparable yes
- Match: 0 of 0 eligible matched, 0 unmatched, 0 fresh peers, informative no

### Reasons

No reasons.

## EEAS

- Download: ok; HTTP 200; 184618 bytes, 1 attempts, 385 ms; pages 1 of 1 ok, 0 failed, stop complete; url https\:\/\/www\.eeas\.europa\.eu\/eeas\/eu\-election\-observation\-missions\-1\_en
- Parse: parser 2\.0; 34 units (24 parsed, 0 partial, 0 unparsed, 10 ignored); 24 claims; relevance 0 in or after the window, 0 unknown, 0 before it; 23 ms
- Ignored: empty\_cell 6, year\_heading 4
- Coverage: all: 1 pages, 34 units, ok
- Snapshot: promoted; fallback no; served 9cf7f6a2113cc37c40efac39aaabee87128fb0fc1c3bf523034cf651184a807a, fetched 2026-12-22T00:10:22.016700Z; baseline units 34; comparable yes
- Match: 1 of 1 eligible matched, 0 unmatched, 6 fresh peers, informative no

### Reasons

No reasons.

## Attention items

| Kind | Source | Date | Text |
| --- | --- | --- | --- |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> District of Columbia\, Mayor and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Wisconsin\, Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> South Carolina\, Governor\, Lieutenant Governor\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Maryland\, Governor\, Lieutenant Governor\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Oklahoma\, Governor\, Lieutenant Governor\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Florida \> Governor\, Lieutenant Governor\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Iowa\, Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Colorado\, Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> South Dakota\, Governor\, Lieutenant Governor\, Secretary of State\, Attorney General\, and ballot measure |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> New Mexico\, Governor\, Lieutenant Governor\, and Secretary of State |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Ohio\, Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Texas \> Governor\, Lieutenant Governor\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Arkansas\, Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Georgia\, Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Illinois\, Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Nevada \> Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Minnesota \> Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> New York\, Governor\, Lieutenant Governor\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Massachusetts\, Governor\, Lieutenant Governor\, Secretary of the Commonwealth\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Vermont\, Governor\, Lieutenant Governor\, and ballot measure |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Alabama\, Governor\, Lieutenant Governor\, Secretary of State\, Attorney General\, ballot measures\, and local elections |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> California \> Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Rhode Island\, Governor\, Lieutenant Governor\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Michigan\, Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Arizona\, Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Connecticut\, Governor\, Lieutenant Governor\, Secretary of the State\, Attorney General\, Comptroller\, and Treasurer |
| partial\_unit | Wikipedia | 2026-11-03 | 3 November\: United States\, midterm elections \> Kansas\, Governor\, Lieutenant Governor\, Secretary of State\, Attorney General\, and ballot measure |
| partial\_unit | Wikipedia | 2026-11-15 | 15–16 November\: Italy\, Chieti\, by\-election |
| partial\_unit | Wikipedia | 2026-11-21 | 21 November\: Alderney\, States |
| partial\_unit | Wikipedia | 2026-11-25 | 25 November\: Sark\, Chief Pleas |
| partial\_unit | Wikipedia | 2026-12-15 | 15 December\, United States \> Wisconsin\, Waukesha County\, Executive\, special election |
| partial\_unit | Wikipedia | 2027-04-06 | 6 April\: United States \> Wisconsin\, Supreme Court |
| partial\_unit | Wikipedia | 2027-06-06 | 6 June\: \> Mexico\, state elections |
| partial\_unit | Wikipedia | 2027-10-09 | 9 October\: United States\, Louisiana\, Governor\, Lieutenant Governor\, Secretary of State\, Attorney General\, Senate\, and House of Representatives |
| partial\_unit | Wikipedia | 2027-11-02 | 2 November\: United States\, off\-year elections \> Mississippi\, Governor\, Lieutenant Governor\, Secretary of State\, Attorney General\, Senate\, and House of Representatives |
| partial\_unit | Wikipedia | 2027-11-02 | 2 November\: United States\, off\-year elections \> Pennsylvania \> Supreme Court |
| partial\_unit | Wikipedia | 2027-11-02 | 2 November\: United States\, off\-year elections |
| partial\_unit | Wikipedia | 2027-11-02 | 2 November\: United States\, off\-year elections \> Kentucky\, Governor\, Lieutenant Governor\, Secretary of State\, and Attorney General |
| undated\_listing | Wikipedia |  | Papua New Guinea\: Parliament \(2027\)\, date not given |
| undated\_listing | OSCE\/ODIHR |  | Bulgaria\: Local Elections \(2027\)\, date not given |
| partial\_unit | Wikipedia |  | Valencian Community\, Les Corts \(no later than 27 June\) |
| unparsed\_unit | Wikipedia |  | 2027 Manipur Legislative Assembly election |
| undated\_listing | OSCE\/ODIHR |  | Tajikistan\: Presidential Election \(2027\)\, date not given |
| undated\_listing | OSCE\/ODIHR |  | Italy\: Parliamentary Elections \(2027\)\, date not given |
| unparsed\_unit | Wikipedia |  | 23 May\: Spain\, regional elections\, local elections \> Community of Madrid |
| undated\_listing | Wikipedia |  | Italy\: Senate \(2027\)\, date not given |
| unparsed\_unit | Wikipedia |  | 3 November\: United States\, midterm elections \> Indiana\, Secretary of State |
| undated\_listing | Wikipedia |  | Saint Kitts and Nevis\: Parliament \(2027\)\, date not given |
| partial\_unit | Wikipedia |  | Canary Islands\, Parliament \(no later than 27 June\) |
| unresolved\_evidence | EEAS |  | Peru\: EU election observation mission \(2026\) |
| unparsed\_unit | Wikipedia |  | 23 December\: Philippines\, Vice President |
| partial\_unit | Wikipedia |  | Parry Sound—Muskoka\, federal by\-election \(on or before 19 July\) |
| undated\_listing | Wikipedia |  | Parry Sound—Muskoka\: federal by\-election \(on or before 19 July\) \(2027\)\, date not given |
| unparsed\_unit | Wikipedia |  | 11 December\: Indonesia\, Vice President |
| unparsed\_unit | Wikipedia |  | 2027 Sicilian regional election |
| unparsed\_unit | IPU |  | Lesotho \| Senate \| Bicameral \| Upper chamber \| Other \| 02 Nov 2022 \| 03 Nov 2022 \| 30 Nov 2027 |
| unparsed\_unit | Wikipedia |  | 2027 Tyrolean state election |
| unparsed\_unit | Wikipedia |  | 3 November\: United States\, midterm elections \> Minnesota \> Hennepin County\, County Attorney |
| undated\_listing | Wikipedia |  | Canary Islands\: Parliament \(no later than 27 June\) \(2027\)\, date not given |
| undated\_listing | Wikipedia |  | Madagascar\: President \(2027\)\, date not given |
| undated\_listing | OSCE\/ODIHR |  | Slovenia\: Presidential Election \(2027\)\, date not given |
| undated\_listing | Wikipedia |  | Republic of the Congo\: Parliament \(2027\)\, date not given |
| undated\_listing | Wikipedia |  | Prince Edward Island\: Legislative Assembly \(on or before 4 October\) \(2027\)\, date not given |
| unparsed\_unit | Wikipedia |  | 7 March\: 2027 Lithuanian municipal elections |
| unresolved\_evidence | EEAS |  | Sao Tome and Principe\: EU election observation mission \(2026\) |
| unparsed\_unit | Wikipedia |  | 2027 Gujarat Legislative Assembly election |
| undated\_listing | NDI |  | Haiti\: 2026 Haiti General Election \(Phase 1\) \(Date TBD\) \(2026\)\, date not given |
| undated\_listing | Wikipedia |  | Poland\: Senate \(2027\)\, date not given |
| undated\_listing | EISA |  | Western Sahara\: Sahrawi legislative election \(2026\)\, date not given |
| undated\_listing | EISA |  | Somaliland\: House of Elders \(Guitr\) \(2028\)\, date not given |
| unparsed\_unit | Wikipedia |  | 2027 Uttar Pradesh Legislative Assembly election |
| unparsed\_unit | Wikipedia |  | 2027 Himachal Pradesh Legislative Assembly election |
| undated\_listing | Wikipedia |  | India\: Municipal Corporation \(2026\)\, date not given |
| unparsed\_unit | Wikipedia |  | 2027 Argentine provincial elections |
| undated\_listing | EISA |  | Somaliland\: House of Representatives \(2028\)\, date not given |
| undated\_listing | Wikipedia |  | Alberta\: Legislative Assembly \(on or before 18 October\) \(2027\)\, date not given |
| undated\_listing | Wikipedia |  | Balearic Islands\: Parliament \(no later than 27 June\) \(2027\)\, date not given |
| unparsed\_unit | Wikipedia |  | 2027 Punjab Legislative Assembly election |
| undated\_listing | OSCE\/ODIHR |  | Greece\: Parliamentary Elections \(2027\)\, date not given |
| partial\_unit | Wikipedia |  | Balearic Islands\, Parliament \(no later than 27 June\) |
| undated\_listing | Wikipedia |  | Italy\: Chamber of Deputies \(2027\)\, date not given |
| unparsed\_unit | Wikipedia |  | 2027 Uttarakhand Legislative Assembly election |
| unparsed\_unit | Wikipedia |  | 17 October\: 2027 Ålandic legislative election |
| undated\_listing | Wikipedia |  | Libya\: Parliament \(2027\)\, date not given |
| unparsed\_unit | IPU |  | Burkina Faso \| People\'s Legislative Assembly \| Unicameral \| Other \| 27 Mar 2026 \| 27 Mar 2026 \| 31 Jul 2029 |
| unresolved\_evidence | EEAS |  | Zambia\: EU election observation mission \(2026\) |
| unparsed\_unit | IPU |  | United Arab Emirates \| Federal National Council \| Unicameral \| Other \| 07 Oct 2023 \| 06 Nov 2023 \| 31 Oct 2027 |
| unresolved\_evidence | EEAS |  | Bangladesh\: EU election observation mission \(2026\) |
| undated\_listing | Wikipedia |  | Somaliland\: Parliament \(2027\)\, date not given |
| undated\_listing | Wikipedia |  | Bahrain\: Parliament \(2027\)\, date not given |
| undated\_listing | Wikipedia |  | Lesotho\: Parliament \(2027\)\, date not given |
| undated\_listing | Wikipedia |  | Oman\: Parliament \(2027\)\, date not given |
| undated\_listing | Wikipedia |  | Equatorial Guinea\: Parliament \(2027\)\, date not given |
| unparsed\_unit | Wikipedia |  | 2027 Upper Austrian state election |
| unparsed\_unit | Wikipedia |  | 17 March\: 2027 Dutch provincial elections |
| undated\_listing | Wikipedia |  | United Arab Emirates\: Parliament \(2027\)\, date not given |
| partial\_unit | Wikipedia |  | Prince Edward Island\, Legislative Assembly \(on or before 4 October\) |
| undated\_listing | Wikipedia |  | Valencian Community\: Les Corts \(no later than 27 June\) \(2027\)\, date not given |
| undated\_listing | Wikipedia |  | Poland\: Sejm \(2027\)\, date not given |
| partial\_unit | Wikipedia |  | Alberta\, Legislative Assembly \(on or before 18 October\) |
| unparsed\_unit | Wikipedia |  | 20 November\: United States\, Northern Mariana Islands \> Attorney General \(2nd round\) |
| unresolved\_evidence | EEAS |  | Colombia\: EU election observation mission \(2026\) |
| unparsed\_unit | IPU |  | Benin \| Senate \| Bicameral \| Upper chamber \| Other \| 30 Jul 2026 \| 30 Jul 2026 \| 30 Jul 2031 |
| undated\_listing | Wikipedia |  | Libya\: President \(2027\)\, date not given |
| unparsed\_unit | Wikipedia |  | 2027 Goa Legislative Assembly election |
| unparsed\_unit | Wikipedia |  | 2027 Italian local elections |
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
| partial\_unit | Wikipedia | 2026-05-19 | 19 May\: United States \> Georgia \> Court of Appeals |
| partial\_unit | Wikipedia | 2026-05-19 | 19 May\: United States \> Georgia \> Supreme Court |
| partial\_unit | Wikipedia | 2026-06-02 | 2 June\: United States \> California \> Los Angeles County\, Board of Supervisors\, Sheriff \(1st round\)\, and Assessor |
| partial\_unit | Wikipedia | 2026-06-02 | 2 June\: United States \> California \> Los Angeles\, Mayor \(1st round\)\, City Attorney \(1st round\)\, City Controller\, and City Council \(1st round\) |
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
| partial\_unit | Wikipedia | 2026-09-03 | 3 September\: Canada\, Ontario \> York—Simcoe\, by\-election |
| partial\_unit | Wikipedia | 2026-09-03 | 3 September\: Canada\, Ontario \> Hamilton East—Stoney Creek\, by\-election |
| partial\_unit | Wikipedia | 2026-09-03 | 3 September\: Canada\, Ontario \> Scarborough Southwest\, by\-election |
| partial\_unit | Wikipedia | 2026-09-12 | 12 September\: Australia\, Northern Territory\, Mulka\, by\-election |
| partial\_unit | NDI | 2026-09-14 | 2026 Philippines \(BARMM\) Parliamentary Elections \| September 14\, 2026 \(ALL DAY\) \| Parliamentary |
| partial\_unit | Wikipedia | 2026-09-14 | 14 September\: \> Canada\, Alberta\, Calgary\-Shaw\, by\-election |
| partial\_unit | Wikipedia | 2026-09-27 | 27–28 September\: Italy\, Reggio Calabria\, by\-election |
| unparsed\_unit | EISA |  | Libya \(from the row above\) \| House of Representatives \| Postponed from April 2026 |
| unparsed\_unit | Wikipedia |  | 19 May\: United States \> Oregon \> Commissioner of Labor |
| unparsed\_unit | A\-WEB |  | Ghana \| 2026 The Presidential Primaries \| 31 Jan 2026 |
| unparsed\_unit | Wikipedia |  | 3 April\: Myanmar\, Vice President |
| unparsed\_unit | Wikipedia |  | 16 July\: United Kingdom\, Norfolk\, police and crime commissioner by\-election |
| unparsed\_unit | EISA |  | Libya \| Presidential \| Postponed from April 2026 |
| unparsed\_unit | Wikipedia |  | April and October\: India\, Council of States |
| unparsed\_unit | Wikipedia |  | May\-June\: Albania\, President |
