## Cómo alinear texto a la derecha

```
\begin{flushright}
TEXTO
\end{flushright}
```

## Cómo rellenar una página

Si en una página, antes de una nueva sección o capítulo, los párrafos se ven muy separados, se puede agregar al final el comando `\vfill` para "rellenar verticalmente".

## Cómo insertar una imagen

```
\begin{figure}
  \includegraphics[height=\textheight-2cm]{trabajos/doscifras/german.jpg}
  \caption{Germán.}
\end{figure}
```

## Cómo evitar sangrado en la primera línea de un párrafo

(útil para poemas)

```
\setlength{\parindent}{0pt}
```

## Cómo insertar una página en blanco

(sin siquiera número de página)

```
\null
\thispagestyle{empty}
\newpage
```