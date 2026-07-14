# Manifesto TrinacriaTech

> **Root the Island · Secure the Future.**
> Il patto della community siciliana di cybersecurity — scritto in pubblico, insieme.

Questo repo contiene **un solo file che conta**: [`manifesto.md`](manifesto.md).
È il testo del manifesto di [TrinacriaTech](https://trinacriatech.it). Vive qui,
in chiaro, perché la community possa proporne le modifiche via **pull request**.

`master` è protetto: le proposte entrano solo dopo revisione dei maintainer.
Genuino o niente.

---

## Come funziona

```
tu ──PR──▶ manifesto.md          i maintainer revisionano e fanno merge su master
                                          │
                                          ▼
                        il sito rigenera automaticamente la pagina
                                          ▼
                         trinacriatech.it/manifesto.html
```

Al merge su `master`, il sito legge `manifesto.md` e lo
pubblica. Non serve toccare il sito: basta il merge qui.

## Come contribuire

1. Fai un **fork** (o un branch, se hai accesso).
2. Modifica **solo** `manifesto.md`.
3. Apri una **pull request** verso `master`, spiegando il *perché* della modifica.
4. Un maintainer revisiona, discute, fa merge.

Piccole PR mirate > grandi rewrite. Una proposta per idea.

## Regole

- Modifica **solo** `manifesto.md`. Markdown puro.
- **Niente** HTML, front-matter (`---`), versione o data: versione e data sono
  derivate in automatico dal commit.
- Tono asciutto, tra pari, vendor-neutral. Niente marketing.

## Dove finisce

→ **https://trinacriatech.it/manifesto.html**
