<a id="eesti"></a>
# H5PEditor.ColumnConnectorAnswerKey

*Eesti keeles · [English](#english)*

Redaktori kaaslasteek (vidin) sisutüübile
[H5P.ColumnConnector](https://github.com/urmasv/h5p-column-connector) („Connect
with Lines”). Ei ole iseseisvalt käivitatav (`runnable: 0`).

## Mida see teeb

- Pakub iga lahtri jaoks välja **„Õiged ühendused eelmise tulbaga/reaga”**
  vidina (`columnConnectorCellConnections`): märkeruutude ripploend eelmise
  tulba/rea lahtritega, mille valik salvestatakse 1-põhiste indeksite
  JSON-massiivina.
- Lahendab lahtri asukoha (mitmes tulp/rida) redaktori välja-instantside puust,
  DOM on varuvariandiks.
- Redaktorivormi kohandused: sunnib „Käitumisseaded” rühma pealkirja; eemaldab
  tulpade loendi liigse „Collapse all content” juhtnupu; sünkroonib tulba/rea
  sõnavara valitud paigutusega (tulbad ↔ read); klapib tulbad/read ja lahtrid
  vaikimisi kokku; kuvab „Lisa pilt” alamväljad lamedalt.

## Sõltuvus

Kasutatakse `H5P.ColumnConnector` `library.json` → `editorDependencies` kaudu.
Repo juur ongi teegi juur; ehitamist pole vaja.

## Litsents

MIT — vt [LICENSE](LICENSE).

## Autorid

Autor ja hooldus: UrmasV.

---

<a id="english"></a>

# H5PEditor.ColumnConnectorAnswerKey (English)

*[Eesti keeles](#eesti) · English*

Editor companion library (widget) for the content type
[H5P.ColumnConnector](https://github.com/urmasv/h5p-column-connector)
("Connect with Lines"). Not runnable on its own (`runnable: 0`).

## What it does

- Provides, for each cell, the **"Correct connections to the previous
  column/row"** widget (`columnConnectorCellConnections`): a checkbox
  dropdown listing the cells of the previous column/row; the selection is
  stored as a JSON array of 1-based indices.
- Resolves the cell's position (which column/row) from the editor's field
  instance tree, with the DOM as a fallback.
- Editor form adjustments: forces the "Behavioural settings" group heading;
  removes the redundant "Collapse all content" control of the columns list;
  keeps the column/row wording in sync with the selected layout
  (columns ↔ rows); collapses columns/rows and cells by default; shows the
  "Add image" subfields flat.

## Dependency

Used via `H5P.ColumnConnector` `library.json` → `editorDependencies`.
The repository root is the library root; no build step is needed.

## License

MIT — see [LICENSE](LICENSE).

## Authors

Author and maintainer: UrmasV.
