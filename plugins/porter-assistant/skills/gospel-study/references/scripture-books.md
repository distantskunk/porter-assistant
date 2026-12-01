# Scripture books, chapter counts and link patterns

Use this to check a scripture reference and build its link when the Porter Assistant connector's check_scripture_references isn't available. It checks books and chapter counts, not verse wording: if a verse matters, read it before quoting.

Link pattern:

- Chapter: https://www.churchofjesuschrist.org/study/scriptures/{volume}/{book}/{chapter}?lang=eng
- Verse: add &id=p{first verse}#p{first verse}. Example: Alma 32:21 → https://www.churchofjesuschrist.org/study/scriptures/bofm/alma/32?lang=eng&id=p21#p21
- Doctrine and Covenants sections use volume dc-testament and book dc (D&C 121:7 → .../dc-testament/dc/121?lang=eng&id=p7#p7). Official Declarations use book od.

Reject a reference whose book isn't listed or whose chapter is higher than the count. Book segments come from the scripture tables of contents on ChurchofJesusChrist.org (November 2026).


## Old Testament (volume: ot)

| Book | Book segment | Chapters | Also written |
|---|---|---|---|
| Genesis | gen | 50 | gen, gn |
| Exodus | ex | 40 | ex, exo, exod |
| Leviticus | lev | 27 | lev |
| Numbers | num | 36 | num |
| Deuteronomy | deut | 34 | deut, dt |
| Joshua | josh | 24 | josh |
| Judges | judg | 21 | judg |
| Ruth | ruth | 4 |  |
| 1 Samuel | 1-sam | 31 | 1 sam |
| 2 Samuel | 2-sam | 24 | 2 sam |
| 1 Kings | 1-kgs | 22 | 1 kgs, 1 kings, 1 ki |
| 2 Kings | 2-kgs | 25 | 2 kgs, 2 kings, 2 ki |
| 1 Chronicles | 1-chr | 29 | 1 chr, 1 chron |
| 2 Chronicles | 2-chr | 36 | 2 chr, 2 chron |
| Ezra | ezra | 10 |  |
| Nehemiah | neh | 13 | neh |
| Esther | esth | 10 | esth |
| Job | job | 42 |  |
| Psalms | ps | 150 | ps, psa, psalm |
| Proverbs | prov | 31 | prov |
| Ecclesiastes | eccl | 12 | eccl, eccles |
| Song of Solomon | song | 8 | song, song of songs |
| Isaiah | isa | 66 | isa |
| Jeremiah | jer | 52 | jer |
| Lamentations | lam | 5 | lam |
| Ezekiel | ezek | 48 | ezek |
| Daniel | dan | 12 | dan |
| Hosea | hosea | 14 | hos |
| Joel | joel | 3 |  |
| Amos | amos | 9 |  |
| Obadiah | obad | 1 | obad |
| Jonah | jonah | 4 |  |
| Micah | micah | 7 | mic |
| Nahum | nahum | 3 | nah |
| Habakkuk | hab | 3 | hab |
| Zephaniah | zeph | 3 | zeph |
| Haggai | hag | 2 | hag |
| Zechariah | zech | 14 | zech |
| Malachi | mal | 4 | mal |

## New Testament (volume: nt)

| Book | Book segment | Chapters | Also written |
|---|---|---|---|
| Matthew | matt | 28 | matt, mt |
| Mark | mark | 16 | mk |
| Luke | luke | 24 | lk |
| John | john | 21 | jn |
| Acts | acts | 28 |  |
| Romans | rom | 16 | rom |
| 1 Corinthians | 1-cor | 16 | 1 cor |
| 2 Corinthians | 2-cor | 13 | 2 cor |
| Galatians | gal | 6 | gal |
| Ephesians | eph | 6 | eph |
| Philippians | philip | 4 | philip, phil |
| Colossians | col | 4 | col |
| 1 Thessalonians | 1-thes | 5 | 1 thes, 1 thess |
| 2 Thessalonians | 2-thes | 3 | 2 thes, 2 thess |
| 1 Timothy | 1-tim | 6 | 1 tim |
| 2 Timothy | 2-tim | 4 | 2 tim |
| Titus | titus | 3 |  |
| Philemon | philem | 1 | philem, phlm |
| Hebrews | heb | 13 | heb |
| James | james | 5 | jas |
| 1 Peter | 1-pet | 5 | 1 pet |
| 2 Peter | 2-pet | 3 | 2 pet |
| 1 John | 1-jn | 5 | 1 jn |
| 2 John | 2-jn | 1 | 2 jn |
| 3 John | 3-jn | 1 | 3 jn |
| Jude | jude | 1 |  |
| Revelation | rev | 22 | rev, revelations |

## Book of Mormon (volume: bofm)

| Book | Book segment | Chapters | Also written |
|---|---|---|---|
| 1 Nephi | 1-ne | 22 | 1 ne, 1 nep |
| 2 Nephi | 2-ne | 33 | 2 ne, 2 nep |
| Jacob | jacob | 7 |  |
| Enos | enos | 1 |  |
| Jarom | jarom | 1 |  |
| Omni | omni | 1 |  |
| Words of Mormon | w-of-m | 1 | w of m, wom |
| Mosiah | mosiah | 29 |  |
| Alma | alma | 63 |  |
| Helaman | hel | 16 | hel |
| 3 Nephi | 3-ne | 30 | 3 ne, 3 nep |
| 4 Nephi | 4-ne | 1 | 4 ne, 4 nep |
| Mormon | morm | 9 | morm |
| Ether | ether | 15 |  |
| Moroni | moro | 10 | moro |

## Doctrine and Covenants (volume: dc-testament)

| Book | Book segment | Chapters | Also written |
|---|---|---|---|
| Doctrine and Covenants | dc | 138 | d&c, d & c, dc, d and c, doctrine & covenants |
| Official Declaration | od | 2 | od, official declarations |

## Pearl of Great Price (volume: pgp)

| Book | Book segment | Chapters | Also written |
|---|---|---|---|
| Moses | moses | 8 |  |
| Abraham | abr | 5 | abr |
| Joseph Smith—Matthew | js-m | 1 | js-m, js m, jsm, joseph smith-matthew, joseph smith matthew |
| Joseph Smith—History | js-h | 1 | js-h, js h, jsh, joseph smith-history, joseph smith history |
| Articles of Faith | a-of-f | 1 | a of f, aof, a-of-f |
