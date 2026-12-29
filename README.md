# *The Scientific Papers of J. Willard Gibbs* (1906)

Both volumes of the collected papers (London: Longmans, Green, and Co., 1906) in one linked book, set in LaTeX.

**For the phone:** [read](https://kokunoyumeto.github.io/mathematical-classics-epub/books/Gibbs_Scientific_Papers_1906.epub) (EPUB, 2.6 MB) · [to be read aloud](https://kokunoyumeto.github.io/mathematical-classics-epub/books/Gibbs_Scientific_Papers_1906_English_to_listen_to.epub) · [all books for the phone](https://kokunoyumeto.github.io/mathematical-classics-epub/)

**[Read the book: PDF, 570 pages](pdf/Gibbs_Scientific_Papers_1906.pdf)**

## What is in it

- All thirty papers. Volume I: thermodynamics, with *On the Equilibrium of Heterogeneous Substances*. Volume II: dynamics,
  the *Elements of Vector Analysis*, the determination of orbits, the electromagnetic theory of light, and shorter papers.
- The editors' preface, the biographical sketch by H. A. Bumstead, the portrait and the diagrams.
- Links: where Gibbs names a page, an equation, a figure or a numbered paragraph, the number leads there. The page numbers of
  the 1906 edition stand in the margin.
- An appendix with a list of Gibbs's notation and what the signs are called today, and a list of 62 misprints of the edition
  of 1906. The text keeps them as printed; a letter in the margin leads to the list.

## How it was made

Volunteers of [Wikisource](https://en.wikisource.org/wiki/Index:Scientific_Papers_of_Josiah_Willard_Gibbs.djvu) typed both
volumes and proofread almost every page. This edition is built on their work; the last page of the PDF names them.

The rest was done by AI:

- Claude Opus 5.6 (Anthropic) at effort max turned the typed text into LaTeX and put right some 660 slips of typing on the way.
- Claude Sonnet 5.6 (Anthropic) at effort medium read every page of both volumes beside the image of the printed page. This led
  to more than 1,300 more corrections, most of them in formulas and tables. Claude Opus 5.6 at effort max entered them and
  looked at the print wherever the case was not plain.
- To test the reading, errors had been planted in the text beforehand; more than 99 in a hundred of them were found. When
  48 pages taken at random were read again after the corrections, only trifles of type came to light, and these are corrected
  too.
- Claude Opus 5.6 at effort max also read the formulas of both volumes for what they say, the displayed ones twice, and
  calculated the tables of vapor-densities (Volume I) and the example of an orbit (Volume II) again from Gibbs's formulas, as a
  check on their figures.

The corrections to the typed text are listed in [data/corrections.tsv](data/corrections.tsv). The tables of numbers were set anew
from the print, and the beginnings of the paragraphs were compared with the print line by line; these changes are not in the list.

Corrections are welcome through the [issues page](https://github.com/KokunoYumeto/gibbs-scientific-papers/issues).

## Files

| | |
| --- | --- |
| [pdf/](pdf/) | the book |
| [tex/](tex/) | the LaTeX source: `main.tex` with the two volumes in `volume1.tex` and `volume2.tex`, and the figures. Run `pdflatex main.tex` three times. |
| [data/misprints.tsv](data/misprints.tsv) | the misprints of the edition of 1906: volume, page, place, what is printed, what it should be |
| [data/corrections.tsv](data/corrections.tsv) | the corrections to the text typed at Wikisource: volume, page of the print, step, typed text, text of this edition. The steps are the conversion (quoted in the markup of Wikisource) and the reading (quoted in LaTeX); ⏎ is a new line. |

This book replaces an earlier partial edition (Volume I, pp. 1–134), which stays in the [history of this repository](https://github.com/KokunoYumeto/gibbs-scientific-papers/tree/336c3e046856fcaeb42259c8570fc2d0a68b6fc8).

## Sources

Page images of the Internet Archive, from the University of Toronto:
[Volume I](https://archive.org/details/scientificpapers01gibbuoft), [Volume II](https://archive.org/details/scientificpapers02gibbuoft).
Typed text: Wikisource, [Volume I](https://en.wikisource.org/wiki/Index:Scientific_Papers_of_Josiah_Willard_Gibbs.djvu) and
[Volume II](https://en.wikisource.org/wiki/Index:Scientific_Papers_of_Josiah_Willard_Gibbs_-_Volume_2.djvu).

## Rights

Gibbs's papers are in the public domain in the European Union and in the United States, and so is the edition of 1906 in the
United States. A faithful copy of a free text creates no new rights, so the text typed at Wikisource is as free as the print.
Where we hold rights, in the AI-produced corrections, links, lists and typesetting, they are dedicated to the public domain
under [CC0 1.0](LICENSE).

---

[Sponsor this work](https://github.com/sponsors/KokunoYumeto)
