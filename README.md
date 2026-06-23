# Z!HSG Prüfungsportal

Lern- und Prüfungsportal der Zofingia Hochschulsektion St. Gallen.

## Link

https://daraschine.github.io/zhsg-pruefung/

## Struktur

```
index.html          ← Einzige HTML-Datei (kein Build nötig)
data/
  BP&BFP_Fragen.json     ← Alle Fragen (aus excel_to_json.py generiert)
  Cantenliste_BP.txt
  Cantenliste_BFP.txt
```

## Hosting auf GitHub Pages

1. Repository erstellen (z.B. `zhsg-pruefung`)
2. Alle Dateien pushen
3. Settings → Pages → Branch: `main`, Folder: `/ (root)`
4. Seite ist erreichbar unter `https://<user>.github.io/zhsg-pruefung/`

## Fragen aktualisieren

Nach Änderungen an den Excel-Fragebögen:
```bash
python3 excel_to_json.py /pfad/zu/excels/
```
→ Generierte `BP&BFP_Fragen.json` in `data/` ersetzen und pushen.

## Tastaturkürzel (Lernmodus)

| Taste        | Aktion              |
|-------------|---------------------|
| Leertaste / → | Umdrehen / Weiter  |
| ←           | Vorherige Karte     |
| Enter       | Als gelernt markieren |
