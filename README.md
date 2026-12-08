# Baby Names Reveal

A full-screen, tap-through story for revealing a baby's names and what they mean. First made for a Yoruba naming ceremony, where one child can receive ten names or more.

![Three screens from the story: the opening, a name with its meaning, and the closing portrait](preview.png)

## Features

- One slide per name, with its meaning
- Auto-advance, tap to skip and hold to pause
- Yoruba tone marks and underdots stay intact as letters animate
- Optional background music with a mute button
- Respects reduced-motion settings
- No build step and no framework

## Getting started

1. Download or clone this repository.
2. Open `index.html` and edit the `BABY` block near the top of the script.
3. Replace `photo.svg` with your own image, or keep the illustration.
4. Host the folder on any static host.

## Options

| Field | Purpose |
|---|---|
| `surname`, `parents` | Family name and sign-off |
| `intro`, `statsTitle`, `tease` | Text on the opening slides |
| `names` | List of names, each with an optional meaning |
| `stats` | Light-hearted facts for the second slide |
| `photo`, `photoAlt` | Closing portrait and its description |
| `music` | Optional audio file you have the right to use |

## Privacy

Anything you publish in a public repository or site can be seen by anyone, including your child's name and photo. The page includes a `noindex` tag, which asks search engines to skip it but does not restrict access.

## Licence

[MIT](LICENSE). Created by [Seun Otitoola](https://seunotitoola.com), built with Claude.
