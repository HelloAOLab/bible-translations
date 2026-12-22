# AAB working notes

The Accessible Ancients Bible (AAB), a public-domain translation derived from the BSB. 66 USX files in this folder, following the standard book division.

**Book count:** the files follow the standard 66-book division, but the AAB counts **70 books**: Psalms is five books by its own internal divisions (1-41, 42-72, 73-89, 90-106, 107-150), and 70 is biblically significant where 66 is not (see the Brief, note 1). Say "70 books" when speaking of the canon, and "66 files" only when speaking of the USX files.

**Read before changing anything:**
- `accessible-ancients-bible-translation-brief.md` — the governing document: goals, rationale, every interpretive commitment, and the master change log. Current status line is the version of record.
- `aab-footnote-drafting-policy.md` — the 17 rules every footnote must follow.

## Tools (use these instead of writing inline scripts)

```
./tools/aab.py verse "ROM 3:25"    # text + footnotes
./tools/aab.py notes "LEV 16:10"   # footnotes only
./tools/aab.py find "soul"         # search running TEXT (footnotes excluded)
./tools/aab.py findnotes "kipper"  # search footnotes
./tools/aab.py count "purgation"   # per-book counts in running text
./tools/aab.py validate            # XML-validate all 66 USX files
./tools/aab.py replace GEN.usx "old" "new"   # safe 1-match replace + validate
```

`find` strips footnotes first, so it shows only what a reader sees. Run it before claiming a term is or is not used in the text; searching raw files conflates text with footnotes and gives false positives.

## Settled terminology (do not re-litigate)

| Term | AAB renders | Not |
|---|---|---|
| kipper (verb) | effect purgation | make atonement |
| chattat | purification offering | sin offering |
| asham | reparation offering; "reparation" or "liability" for the debt itself (Lev 5:6-7; Num 5:7-8) | guilt offering |
| olah | ascension offering | burnt offering |
| shelamim | well-being offering | peace offering |
| kapporet | throne seat (object) | mercy seat, atonement cover |
| hilastērion, Rom 3:25 | place of purgation (function) | propitiation, atoning sacrifice |
| yom hakkippurim | Day of Purification | Day of Atonement |
| reach nichoach | soothing aroma | pleasing aroma |
| hasatan (OT, with the article: Job 1-2; Zech 3) | the Accuser | Satan (valid; footnoted at each) |
| Satanas (NT) | Satan (notes show the link to the accuser of Job and Zechariah where present: Luke 22:31; Rev 12:9-10) | the Accuser |
| qedoshim / hagioi | holy ones (one name across both Testaments: the council, then the church; see the Brief) | saints |
| chasid | godly ones | holy ones, saints |
| bene elim / bene ha-elohim | sons of God | heavenly beings |
| nephesh / psychē | life, self, person | soul (kept only where it means the inner self) |
| sarx | flesh where it names the old life under Sin (Rom 7-8; 1 Cor 3; Gal 5); natural English elsewhere ("illness," Gal 4:13) | sinful nature |
| pistis Christou (genitive) | the faithfulness of Christ | faith in Christ |
| raqia | firmament | expanse |
| tehom | the deep / the deeps ("depths" only for the sea at the crossing or in a storm and the depths of the earth; plain English at Deut 8:7; Ps 36:6; 78:15) | depths, ocean depths |
| zera / sperma in the promises to Abraham and David | seed (not wooden: natural English where the verse is not the promise) | offspring, descendants |
| archē (spiritual powers) | ruler(s) | principalities, dominion |
| teraphim | household gods by context ("idols" at Ezek 21:21; Zech 10:2); main note Gen 31:19 | one word everywhere |
| tannim (ruin passages) | jackals (Ps 44:19 "dragons," marked a conjecture); main note Isa 13:22 | dragons (tannin is a different word) |
| benot ya'anah | ostriches; siren tradition in the shared note at Isa 13:21 | sirens |
| Sheol / Hades / Gehenna / Tartarus / Abyss | each kept by name | hell (modern "hell" suggests a present realm of torment; Sheol/Hades is where the dead wait, Gehenna the judgment to come) |

The act is "purgation"; the offering and the day are named by their result, "purification." Both are deliberate. See the note on Lev 1:4.

## House style

- **No em dashes** in footnotes or Brief prose (only inside a direct quotation).
- Footnotes explain to an ordinary reader at an eighth-grade level; every claim carries its Scripture reference.
- State the positive; do not deny a position to make a point.
- Name Satan plainly; never in-house shorthand.
- Ground claims in Scripture, not in later theologians.
- Household logic: identity comes from the father's house in life and death, limited by faith shown in obedience (Rom 9:6; John 8:39); the gods of the nations rule under God the Father, Maker of all. See "The Family as One" in the Brief and the notes at Gen 25:8 and 31:19.
- The dead wait (Luke 16:22-23; Rev 6:9-11), and all rise to face judgment (John 5:28-29; Rev 20:12-13); the second death follows for the wicked (Rev 20:14). Notes state this positively and never say the dead cease to exist.
- Salvation: faith alone saves, and saving faith goes on to do good works (Eph 2:8-10; Jas 2:17). Those the Father brings into His family are kept by Him (John 10:28-29; Phil 1:6) and work out their salvation with fear and trembling (Phil 2:12-13); there is no cycle of saved, lost, and saved again. Test readings against the thief on the cross (Luke 23:40-43).
- In replies to the owner, link **every** verse reference to Seed Bible, quoted or only named, including lists and ranges; never make the owner ask: `https://seedbible.org/?translation=AAB&book=ISA&chapter=13&verse=21` (USFM book code; `verse` takes a single verse, a range like 3-7, or a list like 3,5,7).

## Private reference material

`reference/` is gitignored. Working papers (systematic theology, the family/corporate-person framework, the owner's own notes on Lamb of the Free) live there locally. Published books, Rillera's *Lamb of the Free* included, may be cited by name in the Brief; the owner's notes on them may not, along with published reference works:

- `reference/DDD.pdf`: *Dictionary of Deities and Demons in the Bible* (van der Toorn, Becking, van der Horst, 2nd ed., 1999). Use it for gods, demons, and spiritual beings named in the text (e.g. Lilith, the se'irim, siyyim, ohim, iyyim, tannin, Azazel). It is copyrighted: never commit it or move it out of `reference/`. The Brief may cite it by name as published scholarship; footnotes still cite Scripture. Outside books (Wisdom of Solomon, 1 Enoch, Qumran texts) may be cited in footnotes only as early witnesses, named as not Scripture, with a rough date and place. Search it with `pdftotext reference/DDD.pdf - | grep -n -i -A8 "TERM"`.

Cloud sessions start from a fresh clone and cannot see `reference/`; only sessions on the owner's machine can read it.

**Use them as background only.** They are never named, cited, or alluded to in a footnote, in the Brief, or in a commit message. Footnotes cite Scripture. This rule is absolute.

## Pending review (raised by the owner; not yet changed)

Remove an item once it is decided and applied.

(None at present.)

## Workflow

Branch `claude/update-bible-aab-3gE8Q`, PR into `main`.

**Start every round by syncing the branch**, before making any edit:

```
git fetch origin
git checkout claude/update-bible-aab-3gE8Q
git merge --ff-only origin/main
```

This branch is reused across rounds, so it is usually behind `main` after the last PR merged. Syncing first keeps each round on a current base.

Then for every change:

1. Make the edit, then `./tools/aab.py validate`.
2. Update the Brief: bump the status line, add a verse-catalog entry, and add master-change-log rows.
3. Commit and push.
4. **Check whether the last PR merged before assuming a PR is open.** `git log origin/main..HEAD --oneline` shows what still needs one. A merged PR cannot take new commits; those need a new PR.
5. Open the PR (or update it if one is genuinely still open).

The repo owner is new to git and merges through the GitHub web UI. Handle all git operations, and report status in plain English: state the PR number, what it contains, and whether it is open or merged. Never leave it ambiguous which PR is live.

Discuss substantive translation choices before applying them. Mechanical fixes (typos, XML, doc-sync of decisions already made) can be applied directly.
