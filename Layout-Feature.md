Layout Feature
---
> You can create a `layout.tex` under the project root folder, and then reference it in other `tex` files.

## Example

### `layout.tex` under project root:

```tex
\documentclass{article}

\usepackage{xeCJK}
\usepackage{ctex}
\usepackage{float}

\usepackage{tikz}
\usetikzlibrary{automata,positioning}

\begin{document}

{children}

\end{document}
```

### Reference it in other `tex` files using `% !layout` 

So you can focus on what you really care in the specific file, no need to write the header and footer again and again. Hooray!

```tex
% !layout

\begin{figure}[H]
    \centering
    \begin{tikzpicture}[>=stealth,
    shorten >=1pt,
    node distance=4cm,
    on grid,
    auto,
    every state/.style={draw=black!60, fill=black!5, very thick}
    ]
    \node[state] (mid)                  {U 公司};
    \node[state] (upper) [above=of mid] {产品 A};
    \node[state] (right) [right=of mid] {产品 B};
    \node[state] (lower) [left=of mid] {C};
    \node[state] (left) [below=of mid] {D};

    \path[->]
    %   FROM       BEND/LOOP           POSITION OF LABEL   LABEL   TO
    (mid) edge node {u.com/path-a} (upper)
    (mid) edge node {u.com/path-b} (right)
    (mid) edge node {u.com/path-c} (lower)
    (mid) edge node {u.com/path-d} (left)
    ;
    \end{tikzpicture}
    
    \caption[xxx]{ yyy }
\end{figure}
```

### You get the preview right away

![Tex Workshop with Layout Feature](blob:https://pasteboard.co/6ed69e56-2b45-409e-8caf-b24aa917dedf)