# BeautifulSoupWork
My personal workspace for learning/getting started in BeautifulSoup, guided by a concrete question regarding a hobby of mine.


***INITIAL IDEA***
The goal is to determine, based on data on game mechanics, what non-player character ('NPC') is the best candidate for a Free-to-play ('alt') account to train Ranged combat on. The alt is Combat level 85; When [aggressiveness](https://oldschool.runescape.wiki/w/Aggressiveness) is based on combat level, an aggressive monster will attack a player whose combat level is less than or equal to twice the monster's level. We'll min-max key features of in-game NPCs to obtain a concrete answer.


***SCRAPING AND FILTERING***
Concerning [this page](https://oldschool.runescape.wiki/w/Bestiary/Free-to-play) detailing NPC features to :
1. Scrape this page (name (nvc), url (nvc, pk), combat level (int), ranged defence (int), hitpoints (int))
2. Union all sub tables
3. Drop all rows where combat level is less than 43
4. Sort by ranged defence
5. Drop all rows where ranged defence is greater than 20
6. For remaining dataset, crawl all remaining links, scrape # of spawns (int), max hit (int) and aggressive (flag)
7. JOIN on url
8. drop all cases where the # of spawns is less than 3 or the NPC is non-aggressive
9. Sort by max hit


***OUTCOMES AND DEPENDENCIES***
Along the way, all but the "number of spawns" part of step 8 was addressed due to the sparse results after filtering, and step 7 was neatly tucked into the scrape via nesting (see "children" in code). [`BeautifulSoup`](https://beautiful-soup-4.readthedocs.io/en/latest/) and [HTTPS `requests`](https://requests.readthedocs.io/en/latest/) were used to pull the pages from the wiki, ["regular expressions" `re`](https://docs.python.org/3/library/re.html) and [string partitioning](https://docs.python.org/3/library/stdtypes.html#str.partition) were used to regulate some data entries that were better as floats but arose as strings while scraping, and [`pandas` DataFrames](https://pandas.pydata.org/docs/) were used at the end for particularly the `.unique()` method, vectorization and filtering when addressing the question inspiring this work.

***FILES***
1. `wikidataBeautifulSoupScraping.md`; markdown file of Jupyter notebook where data was scraped,
2. `wikidataCleaningAndFiltering.md`; markdown file of Jupyter notebook where scraped data was cleaned,
3. `wikidataRaw.txt`; outputs from `...Scraping.md`,
4. `wikidataClean.csv`; outputs from `...Filtering.md`.
Final commentary seen in `...Filtering.md`.