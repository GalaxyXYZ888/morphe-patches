# Keyword filter rules

The official Morphe keyword filter hides a video when any one of your keywords appears in it. If you add `ending` to avoid GTA 6 spoilers, you also lose every other video with "ending" in the title.

This patch lets one line combine several words:

```
(gta 6 | gta vi) + (ending | endings) !no spoiler
```

That line hides videos that mention GTA 6 and an ending, unless they also say "no spoiler".

## Setup

Patch YouTube with this patch and the official `Hide layout components`. In the app, open the Morphe settings and find **Keyword filter**. Write your rules in **Keywords to hide**, one per line, next to any normal keywords you already have.

Rules only run where the filter is on, so turn on the switches you need, such as **Hide Home videos by keywords** and **Hide search results by keywords**.

## Syntax

| Write | Meaning |
|---|---|
| `gta 6 + spoiler` | Both must appear |
| `gta 6 + (ending \| final boss)` | `gta 6` and at least one of the group |
| `gta 6 !trailer` | `gta 6`, but not if `trailer` appears |
| `gta 6 + ending !(no spoiler \| no spoilers)` | Not if either phrase appears |

Put a space on both sides of `+`, and a space before `!`. A line without ` + ` or ` !` is treated as a normal keyword, so `c++`, `what!?` and `@SomeChannel` work as they did before.

A rule needs at least one word that must appear. `!trailer` on its own is not valid, and neither are unclosed brackets or brackets inside brackets. The app shows "Keyword rule not valid" once for a line it can't use, then ignores that line.

## How words match

Every word in a rule is matched as a whole word, in any casing. `end` matches "The End" but not "rendering".

Spaces and punctuation don't matter, so `gta 6` also finds "GTA6" and "GTA-6". It does not find "GTA 60".

Plurals count as different words. Write `(spoiler | spoilers)` if you want both. Accents count too, so `história` does not find "historia".

The words of a phrase have to be next to each other. `!no spoiler` does not cover "no big spoiler".

A rule looks at all the text of a video together, including the channel name. `gta 6 + spoiler` hides a video called "GTA 6 news" from a channel called "Spoiler Zone". `!trailer` also keeps a video visible when "trailer" is only in the channel name.

With `(gta 6 | gta vi) + (ending | endings) !no spoiler`:

| Title | Result |
|---|---|
| GTA 6 ending explained | hidden |
| GTA VI: all endings | hidden |
| GTA 6 ending, no spoiler review | shown |
| GTA 6 ending, no spoilers | hidden, because `spoilers` is not `spoiler` |
| GTA 6 map size | shown |

## Example for GTA 6 spoilers

```
(gta 6 | gta vi | grand theft auto 6 | grand theft auto vi) + (spoiler | spoilers | leak | leaks | leaked | ending | endings | epilogue | final mission | final boss | dies | death | betrayal) !(no spoiler | no spoilers | spoiler free | trailer)
(jason | lucia) + (gta | vice city) + (dies | death | betrays | betrayal | ending)
```

The second rule asks for `gta` or `vice city` because Jason and Lucia are common names. Without it, you would also hide things like a Jason Momoa interview about a death scene.

Words such as `story`, `final` and `last` also turn up in plenty of harmless titles, so expect false hits if you add them.

## Limits

A title that avoids all of your words gets through, such as "You won't believe what happens to him".

Rules hide videos, Shorts, posts and comments one at a time. The official filter can also remove a whole shelf when everything in it matches your keywords, and rules don't do that.

The patch changes the code of the official keyword filter. If a Morphe update rewrites that code, patching can stop with an error until I update this patch.
