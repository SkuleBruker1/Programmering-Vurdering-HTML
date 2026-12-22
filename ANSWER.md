# Spørsmål og svar

## Spørsmål
Fix teksten i telefonen. Bildet viser at «TID BRUKT:» og «30-55 timer.» ikkje er riktig alineerte, og eg lurte på om eg måtte byte font.

## Svar
Det er ikkje nødvendigvis fonten som må bytast. Problemet er telefonteksten sin layout: «TID BRUKT:» og «30-55 timer.» var i same fleksible line, noko som kan gi ulike bredd og posisjonar når den spesielle fonten lastar eller har ulike teiknbreddar.

Eg endra teksten i `GTA 6 Nettside/index.html` til to separate spans:
- `tlf-label` for «TID BRUKT:»
- `tlf-tid` for «30-55 timer.»

I `GTA 6 Nettside/style/style.css` brukar `.tlf-message` no ein kolonnelayout som sentrerer begge tekstdelane. `.tlf-tid` held fram med den tilpassa fonten `Tid-Font` frå `font/tid.ttf`.
