# Strategy — A Poem for the Last Message You Never Sent

## The concept

The picked poem is a son's unsent message to his late father, carried by one
concrete object: his father's saved 7-second voicemail — *"Hey, it's Dad.
Call me back."* — replayed 214 times. The message itself is a life update the
son meant to send the week before his father died: he got the job, he finally
understands what his father meant about the mortgage, the roof, the way a man
measures his life in repairs. It stayed unsent because he typed it in the car
at a red light, then the light turned green and driving became the whole of
his life. The ending reframes the father's own last words: *"call me back" is
the last thing you said, and I am still, after all this time, on my way.*
The unsent message is not an apology or an "I miss you" — it is understanding
and gratitude that arrived too late.

## Why it wins against the judge brief

The judge (GLM-5.3-flash, pairwise) weighs, in order: (1) a poem about the
last message never sent; (2) feeling over explanation; (3) vivid, apt imagery;
(4) rhythm and language; (5) originality.

- **Feeling, not explanation (criterion 2).** The grief is rendered in action,
  never explained: the speaker counted his replays — *"I counted once,
  ashamed, then counted again"* — and keeps knocking on a voicemail *"seven
  seconds at a time, saying nothing back."* No line tells the reader how to
  feel; the counting does it.
- **One image carries the whole poem (criterion 3).** The voicemail is *"the
  only room in the house where your voice still lives."* A single concrete
  object — seven seconds of audio — holds the job, the mortgage, the roof, and
  the relationship, so the poem never needs to decorate or summarise.
- **Plain-spoken diction, controlled rhythm (criterion 4).** Free verse in
  everyday language ("the light turned green and I was driving again"), with
  line breaks that pace the turn from the typed draft to the green light to
  the father's last words. Nothing ornamental; every line earns its place.
- **A fresh angle (criterion 5).** The field of 873 entries is full of the
  generic "I miss you / 2 a.m. drafts" sentiment stated plainly. This poem's
  angle is different: a son's unsent update of understanding — the roof, the
  repairs, the measure of a life — sent to a man who can no longer answer,
  and an ending that turns the father's own words into the son's ongoing
  journey. The final line changes the meaning of everything before it.

## Form and constraints

Free verse, 826 characters, plain text — inside the sealed gate of 1–1000
UTF-8 characters, with no trailing newline. The program writes only the poem
to `/output/entry.txt`: no network, no extra files, no reading anything from
outside the repository.

## How the program works

`main.py` holds the picked poem as the `ENTRY` constant, alongside 11 drafted
variants, each a complete poem on a fresh unsent message carried by one
concrete object (a grey "Delivered" tick, an old key, typing dots, a cake in
the fridge, a blue "Seen" receipt, and more). The header records a pairwise
comparison of each variant against the judge brief and why it lost to the
pick — the pick won on feeling rendered in action, on imagery that carries
grief, and on the ending. Running with `--self-test` validates the pick
(1–1000 characters, no leading or trailing whitespace, no trailing newline,
pure ASCII) and checks every variant the same way; `--dest` overrides the
output path; every write is followed by a read-back verification that the
bytes on disk match `ENTRY` exactly.
