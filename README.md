<div align="center">

# 🔐 Tilburg Treasures · Split Clues

**The teammate page for the safe-cracking challenge in *Tilburg Treasures*,<br>an AR treasure hunt for first-year students at Tilburg University.**

![No app needed](https://img.shields.io/badge/app-none%20needed-2ea44f)
![Single HTML file](https://img.shields.io/badge/one%20file-no%20dependencies-blue)
![No tracking](https://img.shields.io/badge/tracking-none-6f42c1)
![Works on any phone](https://img.shields.io/badge/works%20on-any%20phone%20camera-orange)

**▶ Live page: [aschiopu-18.github.io/tt-clues](https://aschiopu-18.github.io/tt-clues/)**

</div>

---

## 🧩 What is this?

In *Tilburg Treasures*, teams of about five walk an AR route across campus and solve a challenge
at each building. At one stop a Victorian safe appears in AR, and its 4-digit code is
**split between everyone in the team**.

The team phone shows a QR code for each player. Scanning it with **any phone camera** opens
this page with that player's share of the puzzle. No app, no account, no download.

## 🎮 How a round works

1. **Scan.** Each teammate scans their own QR code from the team phone.
2. **Solve your rebus.** Every player first cracks an emoji rebus to unlock their clue:

   > ☀️ + 🌸 = ?  &nbsp;→&nbsp; **SUNFLOWER**

   Teammates never get the same one. Stuck? After two misses the page gives the first letter,
   and after four it offers the answer.
3. **Read it out.** Each player reads their clue to the team, for example *"The third digit is
   7 more than the second digit."* Some clues are about the building the team is standing in
   front of.
4. **Crack the safe together.** Only all the clues together pin down exactly **one** code, and
   every clue is needed. A notepad grid on the page lets each player cross off digits as the
   team talks it through.

The point is the talking: nobody can open the safe alone, so a group of strangers has to work
it out out loud.

## 👋 The "about you" page

The same page also hosts a small get-to-know-you step. A link starting with `#p1|` shows two
light questions instead of a clue ("What did you almost study instead?"). Later in the game the
answers come back as a memory card game about the people in your own team.

## 🔒 Privacy

- **Clue pages store nothing on a server.** The whole puzzle travels inside the link (after
  the `#`, which browsers never send to the server). The page only keeps your notepad in your
  own browser tab (`sessionStorage`).
- **"About you" answers** (a first name and two short answers) go to the game's database only
  so your team's phone can read them back. **They are deleted when your team finishes the game.**
- No cookies, no analytics, no third-party scripts. It is one self-contained HTML file.

---

## 🛠️ For maintainers

<details>
<summary><b>Hosting and updating</b></summary>

The page is served by GitHub Pages from this repository (`main`, folder `/ (root)`). The app's
default address is `ClueChallenge.DefaultBaseUrl`; another address can be set with
`"clueBaseUrl"` at the top of the objectives JSON.

To update the live page, upload the new `index.html` here (Add file → Upload files). Pages
redeploys within a minute.

</details>

<details>
<summary><b>Link format</b></summary>

```
#v2|team|player|players|seed|tokens        (URL-encoded)
```

- `seed` picks each player's rebus from `REBUS` in `index.html` (player *p* gets
  `REBUS[(seed + p - 1) % count]`, so teammates never share one).
- `tokens` are clues joined with `.`, e.g. `S17`, `P13=9`, `X2=4`.
- A clue about the building is `Q<digit>~<base64url sentence>`. The answer digit is **not**
  in the link.
- Old `v1|team|player|players|tokens` links (no rebus) still work.
- ⚠️ The sentences in `clueText()` must stay **identical** to `CluePuzzle.Clue.Text()` in the
  Unity app.

"About you" links: `#p1|team|player|players|seed|<database host>|<event code>|<team id>`.

</details>

<details>
<summary><b>Firebase rule for the "about you" answers</b></summary>

The page writes `{name, answers:[{q,a}], at}` to `games/<CODE>/people/<teamId>/<player>.json`.
The database refuses these writes until the rules allow them. In the Firebase console
(Realtime Database → Rules), add this inside `games/$code`, next to the existing `teams` rule:

```json
"people": {
  "$team": {
    ".read": true,
    ".write": true,
    "$player": {
      ".validate": "newData.hasChildren(['name']) && newData.child('name').isString() && newData.child('name').val().length <= 20 && (!newData.child('answers').exists() || newData.child('answers').numChildren() <= 2)"
    }
  }
}
```

`.write` on `$team` also lets the app delete the team's answers at the end of the game.

</details>

---

<div align="center">
<sub>Part of <b>Tilburg Treasures</b>, a campus ice-breaker game built for a BSc Cognitive Science & AI research internship at Tilburg University (2026).</sub>
</div>
