# What I Learned

One entry per session. My own words, no copy-paste.

## Session 1 - Variables and Types

**1. The difference between "three" and three is that one is seen as a number
and one is seen as like a thing to search for.**

> CLOSE, but one word is off. `"three"` is not a number. It is **text** - the
> word three, spelled out. TypeScript calls text a `string`.
>
> Warehouse version: `"three"` is a sticky note with THREE written on it.
> `3` is actually three items on the shelf. You can count the items.
> You cannot count a sticky note.
>
> You nailed the second half though. `three` with no quotes = "go find the box
> labeled three." Quotes mean stuff, no quotes means a name.
>
> Fixed: `"three"` is TEXT. `three` is a BOX NAME. `3` is a NUMBER.

**2. I would use TypeScript instead of JavaScript because TypeScript will
highlight errors as they occur for me to catch, whereas JavaScript may allow
errors to persist and I may not know until it breaks at runtime.**

> This one is correct and you said it better than most tutorials do.
> "Breaks at runtime" is exactly the right phrase - runtime means while a
> real person is using it. That is the worst possible time to find out.
>
> Keep this answer. It is an interview-ready answer as written.

**3. The 3 parts of let purchasePrice: number = 2499; are: "let", "number"
and "2499"**

> There are FOUR parts and you skipped the one you invented yourself.
>
>     let purchasePrice: number = 2499;
>      |        |          |       |
>      |        |          |       +-- 2499     the stuff inside
>      |        |          +---------- number   the sticker (what fits)
>      |        +--------------------- purchasePrice   the NAME - you made this up
>      +------------------------------ let      "build me a box"
>
> Easy to forget the name because it is the only part that feels like
> nothing. But it is the only part that is yours. `let`, `number`, and the
> `:` and `=` are all fixed words the language handed you. `purchasePrice`
> you invented, and you could have called it `pickle`.
>
> Marker on the box = the name. Sticker rating what fits = the type.

---
