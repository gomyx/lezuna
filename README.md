# sotaleg

sotaleg is a small command-line program. You give it a place to look, it reads through what it finds there, and it hands back a short list of things that deserve a second glance. It is the sort of helper you set up once and then forget about, until the day it stops an awkward mistake from reaching the people who use your product. Everything happens on your own computer, and your material is left just as you wrote it.

We wrote this guide the way we would explain it to a new colleague over lunch. First you will put the program in place. Then you will try it on real material, pick the habits you want to keep, and learn how to read its verdict. You do not need any special background, and you can stop after the second step if a quick look is all you were after. The later parts are there for the day you want your build to do the looking for you, so nobody has to remember to run it by hand.

## The idea

sotaleg is a translation file validator built with Python. It takes your original language as the reference, then goes through every other language to validate that keys line up, that nothing is blank and that placeholders such as `%s` survived the trip. Your preferences sit in a config document.

## Putting it in place

Copy the single file `sotaleg` somewhere on your path and make it runnable. Happy to compile things yourself? Build from source and you'll get one binary to drop in the same spot.

## Trying it

```bash
sotaleg ./i18n --source en
```

Want a quieter report that only shows the dangerous stuff?

```bash
sotaleg ./i18n --source en --severity error
```

## Choosing habits

Save them in `.sotalegrc` and everyone on the team gets the same answers.

- `--source` picks the reference language.
- `--severity` hides softer notes when set to `error`.
- `--batch-size` controls the chunk size, with 1000 items as the ceiling.
- `--timeout` is how long we wait, 10 seconds by default.
- `--port` is the local port, 44810 unless you change it.

## Reading the verdict

| Exit code | What it indicates |
|---|---|
| 0 | ok, ship it |
| 1 | problems found, worth a look |
| 7 | bad input, probably a broken JSON comma |

## What you'll see

```
i18n/es.json: 2 errors, 1 note
  ERROR  cart.total     lost placeholder %s
  ERROR  nav.help       key is missing
  note   nav.home       same text as source
```

That last note is often harmless, since some words really are identical. Skim it and move on.

## Where it can't help

It won't judge tone or meaning. A sentence can pass every check and still make a native speaker wince, so please keep a human reviewer in the loop. It also can't see text that was typed straight into your code and never added to a table.

Screen space is another blind spot. Some languages run long, and only a look at the real interface will show a clipped label. Finally, languages with several plural forms may trigger notes about keys your original doesn't have. Check them once, and if they're intended, record that decision for the next person. Big sets are handled in chunks, so give those a moment.

One habit we've grown fond of is running the check right before lunch on release day. It takes very little effort, and if something is off there's still a whole afternoon to sort it out. Write down who to ask for each language, too. When a note shows up for one you can't read yourself, you'll know exactly whose door to knock on. Send them the key name and the original sentence, and they can usually answer in a minute.

It's a small ritual, and it saves a red face later.

Cheers to fewer surprises in every language!

Happy shipping!
