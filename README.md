# DBD al oído

**[Listen on the web](https://felipenugo.github.io/dbd-al-oido/)** · 11 standalone episodes · 77 chapters · 87 minutes · Audio and transcripts in Spanish

Why would a database ignore a perfectly good index? How can two doctors leave a hospital without anyone on call, even when both checked the rota? Each episode starts with a story and uses it to explain a database design decision.

Pick the concept you find difficult and go straight to the explanation. You can listen in any order, without lecture slides, a textbook or an account.

## Find a topic

Open **Buscar** or press **Ctrl K**, **⌘ K** or **/**. Try `hash join`, `B+`, `SSI` or `vistas materializadas`. Search covers episode titles, chapter names, keywords and transcripts. Choose **Desde el inicio** to hear the full story, or tap a chapter to jump straight to the explanation.

| If you want to understand… | Start here |
| --- | --- |
| When a table scan beats an index | [La puerta del concierto](https://felipenugo.github.io/dbd-al-oido/#ep-01) |
| What fits in a database block | [La mudanza del archivo](https://felipenugo.github.io/dbd-al-oido/#ep-04) |
| Why tree height and lookup cost differ | [Un árbol, tres números](https://felipenugo.github.io/dbd-al-oido/#ep-10) |
| How to count the internal nodes of a B+ tree | [La cuenta de las hojas](https://felipenugo.github.io/dbd-al-oido/#ep-11) |
| Which query rewrites preserve the answer | [Una consulta, muchos caminos](https://felipenugo.github.io/dbd-al-oido/#ep-05) |
| How row counts affect sorting and duplicate removal | [El tamaño de una respuesta](https://felipenugo.github.io/dbd-al-oido/#ep-06) |
| How memory changes the choice of join algorithm | [Dos listas en el muelle](https://felipenugo.github.io/dbd-al-oido/#ep-07) |
| Why making one query faster can slow down the workload | [La hora punta](https://felipenugo.github.io/dbd-al-oido/#ep-08) |
| When to refresh a materialized view | [El café de las ocho](https://felipenugo.github.io/dbd-al-oido/#ep-03) |
| Snapshot isolation, write skew and SSI | [La guardia vacía](https://felipenugo.github.io/dbd-al-oido/#ep-02) |
| What survives a crash or a lost disk | [Cuando vuelve la luz](https://felipenugo.github.io/dbd-al-oido/#ep-09) |

## Listening on the go

- **Take one episode offline.** Select an episode and tap **MP3**. The file plays independently in a compatible audio player. Download it before losing reception.
- **Resume later.** The web player keeps your position, playback speed and saved chapters in the current browser when local storage is available.
- **Read along.** Open **Guion** for the transcript. Select a chapter heading to hear that section again.
- **Check your understanding.** Each episode includes a question and a variation with a short explanation. Both are optional.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| Ctrl K, ⌘ K or / | Open search |
| ↑ or ↓ | Move through results |
| Enter | Play the selected result or the first match |
| Esc | Close search |
| Space | Play or pause when focus is outside a control |
| ← or → | Skip 15 seconds when focus is outside a control |

## Run locally

This repository contains the static website served by GitHub Pages. Download the repository as a ZIP, extract it and open `index.html`. Keep the MP3 files beside the page for playback. The interface, transcripts, search index and illustrations are embedded in the HTML. No build step or external API key is required.

A direct link such as [the chapter on two-pass hash joins](https://felipenugo.github.io/dbd-al-oido/#ep-07-c05) opens the specified chapter. Press play when ready. Each browser and device keeps its own progress.

## Sources and credits

An independent study project by [Felipe Núñez](https://github.com/felipenugo) · [LinkedIn](https://www.linkedin.com/in/felipe-nunez-gomez/)

The explanations follow the teaching model used in *Disseny de Bases de Dades* at the Barcelona School of Informatics, Universitat Politècnica de Catalunya (FIB · UPC). Students using the course materials can also search by question number, from 251 to 521. The website does not redistribute the question bank or lecture PDFs.

Scripts were developed with AI assistance. Voices were generated with ElevenLabs. The embedded Manrope typeface is distributed under the SIL Open Font License included in the HTML.
