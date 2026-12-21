# Feedback Computing (FeBID) Authors Atlas

**Open the atlas: https://zebozebo702.github.io/FeedbackComputing_atlas/**

A map of the people of **Feedback Computing, the International Workshop on Feedback Computing**: a workshop on feedback control in computers: a system measures itself and corrects itself, like a thermostat.

- Every circle is a person who wrote a paper or gave a talk at Feedback Computing.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's Feedback Computing papers and co-authors.
Type a name or a word of a title in the search box.

## A workshop with several hosts

Feedback Computing has its own organizers and programme committee, but it met together with bigger conferences
(its *hosts*). Until 2011 it was called FeBID, the International Workshop on Feedback Control Implementation and Design in Computing Systems and Networks. It met with NOMS (2006), IM (2007), SIGMETRICS (2008), CPS Week (2009 and 2015), EuroSys (2010), and with ICAC in 2011-2014, 2016 and 2017.

| Host | Conference | Years |
|---|---|---|
| NOMS | IEEE/IFIP Network Operations and Management Symposium | 2006 |
| IM | IFIP/IEEE International Symposium on Integrated Network Management | 2007 |
| SIGMETRICS | ACM International Conference on Measurement and Modeling of Computer Systems | 2008 |
| CPS Week | Cyber-Physical Systems Week | 2009, 2015 |
| EuroSys | European Conference on Computer Systems | 2010 |
| ACSOS (ICAC) | IEEE International Conference on Autonomic Computing and Self-Organizing Systems (International Conference on Autonomic Computing until 2019) | 2011-2014, 2016-2017 |

In the [joint atlas of all conferences](https://zebozebo702.github.io/Atlas_Science/) the Feedback Computing galaxy
lies partly inside the galaxy of ACSOS (ICAC), as much as its share of the editions held there.

## What is inside

The papers and talks of every edition that could be found (see `data/workshops.yaml`). The exact numbers of the
current build are in [`data/stats.json`](data/stats.json).

- **Papers** come from dblp, which gives every author an id of their own: the workshop's own proceedings, or its
  part of a book shared with other workshops (found by the pages of the book's table of contents).
- **Talks** (keynotes, tutorials, panels) and some papers come from the programme pages of
  the workshop and of its host. They are shown with a label and counted apart from the papers.
- **Not complete yet**: the papers of 2006, 2007, 2009, 2015, 2016 and 2017, most papers of 2012 (only one is known), and some sessions and session chairs.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, record of the proceedings |
| `data/sources/items.tsv` | one row per paper or talk: edition, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each edition, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
