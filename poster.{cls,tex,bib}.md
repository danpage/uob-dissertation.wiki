# The `poster`       template

- The files
  `poster.tex`
  and
  `poster.bib`
  are the template itself;
  they should be altered to reflect your own content.
  Note that the latter is a
  [BibTeX](https://en.wikipedia.org/wiki/BibTeX)-based
  bibliography database, as used by the former via the
  [BibLaTeX](https://ctan.org/pkg/biblatex)
  package.

- The file
  `poster.cls`
  is a class, which offers support functionality to and enforces a uniform
  style on the template;
  it should remain unaltered.
  The class allows a range of options:

  - `author`
    specifies the author     name;
    this should be formatted as
    `FirstName LastName` (not `Initial LastName` for example),
  - `supervisor`
    specifies the supervisor name;
    this should be formatted as
    `FirstName LastName` (not `Initial LastName` for example, and with an optional title such as `Dr.` or `Prof.` if/where it makes sense),
  - `degree`
    specifies the degree programme;
    this should be one of `BSc`, `MEng`, `MSci`, `MSc`, or `PhD`,
  -    `title`
    and
    `subtitle`
    specifies the dissertation title and subtitle respectively;
    these should be correctly [capitalised](https://en.wikipedia.org/wiki/Capitalization#Title_case),
  - `type`
    specifies the dissertation type,
    which depends on the degree programme:

    1. for the MEng degree programme
       the type should be either `enterprise` or `research` to reflect the stream,
    2. for the MSc  degree programme
       the type should be `$X/Y/Z$` to indicate `X`%, `Y`% and `Z`% of type I, II, and III,
    3. otherwise
       the type is irrelevant, so can be ignored.

  - `year`
    specifies the 4-digit year of submission
    (for example `2014`, rather than an academic year such as `2013/14`),
  - `board`
    specifies the poster board number;
    this can be left blank if the board number is unknown.

- The rendered
  [PDF](https://en.wikipedia.org/wiki/PDF)
  output
  `./build/poster.pdf`
  can be selectively built by using the command

  ```sh
  make ./build/poster.pdf
  ```