# The `lipsum-par` Package (Version 0.1.0)

Generate _lorem ipsum_ text divided into paragraphs.

```typ
#import "@preview/lipsum-par:0.1.0": *
```

After importing this package, there are four simple functions available to you.

```typ
#lorem-parlengths(..lengths)
```
Pass ints to receive a paragraph of each length. For example, `#lorem-parlengths(15, 52, 87, 3)`
will produce four paragraphs, each of the requested length.

```typ
#lorem-parcount(parlength, parcount)
```
Pass (X, Y) to receive Y paragraphs, each of length X.

```typ
#lorem-split-by-pars(totallength, parlength)
```
Pass (X, Y) to receive X total words, divided into paragraphs of length Y. The final paragraph
may be shorter.

```typ
#lorem-split-into-pars(totallength, parcount)
```
Pass (X, Y) to receive X total words, divided into Y paragraphs. The final paragraph may be shorter.

