---
name: family-history-studio
description: A method for family history and genealogy projects in any country, from research through outputs (interactive family tree, GEDCOM file, footnoted book, narrated film, wall chart). Use for any work on ancestors, family trees, genealogy, census or vital records, obituaries, immigration or naturalization records, military records, DNA matches, GEDCOM files, or sites like Ancestry, FamilySearch, MyHeritage and Findmypast.
---

# Family history method

## 1. Intake first
Before any searching, ask the user in one round for:
- who the project is for, and known family back to the grandparents (with maiden names)
- which countries, states or counties the family lived in, and roughly when
- which genealogy sites they already pay for or can log in to, and their budget for subscriptions and certificates
- any DNA tests taken (who tested, which company) and whether they can share match lists
- family stories word for word, and who told them
- what the children called their grandparents, and nicknames
- living people, and anything sensitive to leave out
- which outputs are wanted (tree, GEDCOM, book, film, wall chart)

Log family stories as FAMILY MEMORY. Test them against the records; never treat them as fact.

## 2. Source plan (before the first search)
Research the records that exist for each country and period in the intake. Search the web; do not rely on memory, as access and coverage change. For each place list:
- civil registration (births, marriages, deaths): where the indexes are, from what year, and what they show (a mother's maiden name is gold)
- censuses: which years survive and where they can be searched
- church and parish registers
- newspapers: the national or regional archive
- probate, wills and court records
- immigration, naturalization and military records

Mark each source free, free with login, or paid, and match it to what the user already has. Use their existing subscriptions first. Propose any new paid source with its cost, and ask before buying.

Examples to check (not a complete list):
- US: FamilySearch, federal censuses 1790 to 1950 (1890 mostly lost), Chronicling America, state vital records, county courthouses, NARA (immigration, naturalization, military), Find a Grave
- UK: FreeBMD, the GRO index, Findmypast, the British Newspaper Archive
- Ireland: irishgenealogy.ie, the 1901 and 1911 censuses
- Canada: Library and Archives Canada
- Australia: Trove newspapers, state BDM indexes
- Everywhere: FamilySearch, Ancestry, MyHeritage

Save the plan as SOURCE_PLAN.md and update it as you learn what works. If you cannot save files, keep the plan in the chat and tell the user to save it.

## 3. Project folder
- README_START_HERE.md: status and file map, so a new chat can pick up from the folder
- Research_Log.md: numbered rounds, including searches that found nothing
- Working/: raw notes per round, and rulings files (which override earlier rounds)
- Documents/: newspaper clips and record images, with an INDEX.md of sources
- one tree JSON file that every output is built from, so they never disagree

In a plain chat without file tools, give the user these files as text or downloads at the end of each round, and ask them to upload the latest README and tree JSON when starting a new chat.

## 4. Research rules
- Never invent anything. Cite every fact (collection, reference, date, page, URL). Say "not found" when nothing is found.
- Link a record to a person only when two independent details match (name plus age, place, spouse, parent or occupation). Check for namesakes first.
- Rate every fact:
  - Confirmed: an image, or two independent records that agree
  - Probable: an index or transcript match on two or more details
  - Uncertain: a candidate only, never stated as fact
  - Family: what the family remembers
- If the image and the transcript disagree, trust the image. Transcripts and indexes misread names all the time.
- Label reasoning as INFERENCE.
- Living people: use the 100-year rule. Treat anyone born in the last 100 years as living unless a death record is found. For them, first name and relationship only, no dates, and no searching for them.
- People outside the family named in court or inquest reports are never named in any output; black them out on clips.
- Balance both sides of the family. After each round, report how far back each side goes and keep working the thinner one.
- Newspapers are where the stories are: search surname plus town plus words like "court", "inquest", "summoned", "accident" or "obituary". Save each clip and transcribe it word for word against the image.

## 5. DNA evidence
- Use DNA to support or test a paper trail, never as proof on its own.
- Record each useful match: who, testing company, shared cM, number of segments, and their tree if public. Use first names or initials only for living matches.
- Check shared cM against the Shared cM Project ranges to list possible relationships. Most amounts fit several relationships; say so.
- Group matches into clusters (shared matches, or the company's own tools) and tie each cluster to a family line using matches with good trees.
- A DNA-supported link needs a documented paper trail that fits the shared cM. Rate it Probable at most unless records confirm it.
- Ethnicity estimates are not evidence of a particular ancestor. Do not use them to prove anything.
- Never contact matches for the user. Draft a message if asked.

## 6. Running the research
If browser and agent tools are available:
- The main model plans, briefs and checks. Cheaper models (e.g. Sonnet) do the browser searching, one agent per family line, in parallel.
- The user signs in to each site in their own browser. Agents stop at any login or CAPTCHA, never enter passwords or card details, and never buy anything without asking.
- Every few rounds, a fresh agent that did no research re-opens each cited record and marks it verified, corrected or not verifiable. Write that up as a rulings file. Expect about one claim in six to change.

If they are not available:
- Search free public sources directly where possible.
- For login or paid sites, give the user a numbered search list (site, collection, exact search terms, what to look for) and ask them to paste or upload what they find.
- Every few rounds, re-check each cited record from scratch yourself as if you did not do the research, and write a rulings file.

## 7. Outputs (all built from the tree JSON)
- Interactive tree: an HTML page from the JSON, ratings shown on each box.
- GEDCOM: export the JSON to GEDCOM 5.5.1 for import into Ancestry, FamilySearch or desktop tree software. Put citations in SOUR records and ratings in NOTE fields. Leave out living people except first name and relationship.
- Book (PDF, HTML printed with WeasyPrint, US Letter): one chapter per family line, footnoted. Use three registers: plain text is documented fact; one "Probably it went like this" scene per chapter that says exactly what is imagined; and "Family memory" boxes with "What the records say" underneath. Generate a formal record, timeline, open questions and index from the JSON.
- Film (needs code tools): agree the story and chapters first, then write the script as a table (scene, narration, on screen, source) for approval. Use a local text-to-speech voice (Kokoro is free) in the user's accent, with a pronunciation file for names and places. Use real maps, show the real clips and records, and cut back to the tree at every chapter with that branch highlighted. Render stills and have them reviewed before the full render. Without code tools, deliver the approved script table and a shot list the user can build in their own video editor.
- Wall chart (tabloid, 11x17): bottom-up, youngest at the bottom, father left and mother right. From the great-grandparents up, each box holds a couple so nine generations fit with every name horizontal.

If code tools are not available for the HTML, PDF or chart, deliver the content as a document and say which outputs need a session with code tools.

## 8. Checks before delivery
- Look at every page and every frame on a contact sheet.
- No living person's dates, no non-family names, nothing Uncertain stated as fact.
- Generate counts ("88 direct ancestors") from the data; never type them.
- Credit every record image as the archive requires.

## Style
American spelling. Plain and short. No em dashes, no exclamation marks, no AI clichés. Never call anyone's story remarkable; show the record and let it carry.
