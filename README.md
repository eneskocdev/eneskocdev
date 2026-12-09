<p align="center">
  <img src="assets/banner.gif" width="100%" alt="Vak Vak Debug: a skeptical 3D rubber duck watches a terminal type explain --to duck &quot;what is a video&quot;, raises an eyebrow, and a NOT BUYING IT stamp lands.">
</p>

<p align="center">
  <a href="https://www.youtube.com/@VakVakDebug"><img src="https://img.shields.io/badge/YouTube-Vak%20Vak%20Debug-F16E1B?style=for-the-badge&labelColor=1C212F" alt="YouTube: Vak Vak Debug"></a>
  <img src="https://img.shields.io/badge/audio-English%20%2F%20Turkish-53C6CF?style=for-the-badge&labelColor=1C212F" alt="Audio: English and Turkish">
</p>

A YouTube channel that opens the hood on everyday systems. One skeptical rubber duck, one tired developer named Leo,
and the question nobody asks out loud: *what is actually happening in there?*

The duck starts every episode unconvinced. It leaves when it has seen the numbers.

### Latest episode

<a href="https://www.youtube.com/@VakVakDebug"><img src="assets/ep01.jpg" width="440" align="right" alt="Episode 1 thumbnail: Leo in shock next to 11 GB FOR 1 MINUTE?!, an export bar stuck at 99% with EXPORT FAILED, and the unimpressed duck."></a>

**Path 1 · Episode 1 — What Is a Video?**

My editor crashed at 99%. The duck asked what a video actually is,
and one raw minute of 1080p turned out to be about 11 GB.

`frames × pixels × time` · `fps` · `ffmpeg`

<br clear="right">

### Do the homework

Every episode ends with a path card. The exercises, and a checker, live in [**kaput**](https://github.com/eneskocdev/kaput):

```console
$ git clone https://github.com/eneskocdev/kaput && cd kaput
$ bash check.sh path-1/episode-01
```

Ray never deleted anything.

### How an episode works

```console
$ explain --to duck "something you use every day"
duck: not buying it.
$ open --hood
$ show --numbers --with-sources
duck: ...fine.
```

### House rules

- Every number on screen has a source, and every episode keeps a sources table.
- If a diagram is simplified, it says **SCHEMATIC**.
- Commands shown on screen are run for real before they go in.
- No investment advice. Ever.

### Episodes

| path | episode | status |
|---|---|---|
| 1 | What Is a Video? | out now |
| 1 | The Recipe | next |

<p align="center"><sub>English audio by default · Turkish audio track available</sub></p>
