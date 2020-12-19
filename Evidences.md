`evidence`:
- `name`
- `type`
- `subtype`

`type`:
- `CS`: CRIME_SCENE, Tatort
- `ME`: MEANS_OF_ESCAPE, Fluchtmittel
- `O`: OFFENDER, Täter
- `TC`: TIME_OF_CRIME, Tatzeit
- `W`: WEAPON, Waffen

`subtype`:
- `CC`: CHARACTERISTIC, Merkmal
- `CG`: CLOTHING, Kleidung
- `CR`: COLOR, Farbe
- `CN`: CONDITION, Zustand
- `DE`: DAYTIME, Tageszeit
- `DT`: DISTRICT, Stadtviertel
- `ER`: ESCAPE_ROUTE, Fluchtweg
- `L`: LOCATION, Ort
- `M`: MODEL, Modell
- `O`: OBJECT, Gegenstand
- `S`: SIZE, Größe
- `TE`: TEMPERATUR, Temperatur
- `TI`: TIME, Uhrzeit
- `W`: WEEKDAY, Wochentag

**evidences:**

**1. weapons:**
- {`name`: `Messer`, `type`: `W`, `subtype`: `O`}
- {`name`: `Axt`, `type`: `W`, `subtype`: `O`}
- {`name`: `Pistole`, `type`: `W`, `subtype`: `O`}
- {`name`: `Hammer`, `type`: `W`, `subtype`: `O`}
- {`name`: `Bronze`, `type`: `W`, `subtype`: `CR`}
- {`name`: `Kupfer`, `type`: `W`, `subtype`: `CR`}
- {`name`: `Messing`, `type`: `W`, `subtype`: `CR`}
- {`name`: `Silber`, `type`: `W`, `subtype`: `CR`}
- {`name`: `Neu`, `type`: `W`, `subtype`: `CN`}
- {`name`: `Gut`, `type`: `W`, `subtype`: `CN`}
- {`name`: `Abgenutzt`, `type`: `W`, `subtype`: `CN`}

**2. crime scenes:**
- {`name`: `See`, `type`: `CS`, `subtype`: `L`}
- {`name`: `Höhle`, `type`: `CS`, `subtype`: `L`}
- {`name`: `Schlachterei`, `type`: `CS`, `subtype`: `L`}
- {`name`: `Friedhof`, `type`: `CS`, `subtype`: `L`}
- {`name`: `Brücke`, `type`: `CS`, `subtype`: `L`}
- {`name`: `Kanalisation`, `type`: `CS`, `subtype`: `L`}
- {`name`: `Wald`, `type`: `CS`, `subtype`: `L`}
- {`name`: `Eisig`, `type`: `CS`, `subtype`: `TE`}
- {`name`: `Kalt`, `type`: `CS`, `subtype`: `TE`}
- {`name`: `Heiß`, `type`: `CS`, `subtype`: `TE`}
- {`name`: `Schwül`, `type`: `CS`, `subtype`: `TE`}
- {`name`: `West End`, `type`: `CS`, `subtype`: `DT`}
- {`name`: `Westminster`, `type`: `CS`, `subtype`: `DT`}

**3. offenders:**
- {`name`: `Mantel`, `type`: `O`, `subtype`: `CG`}
- {`name`: `Hut`, `type`: `O`, `subtype`: `CG`}
- {`name`: `Umhang`, `type`: `O`, `subtype`: `CG`}
- {`name`: `Anzug`, `type`: `O`, `subtype`: `CG`}
- {`name`: `Winzig`, `type`: `O`, `subtype`: `S`}
- {`name`: `Klein`, `type`: `O`, `subtype`: `S`}
- {`name`: `Durchschnitt`, `type`: `O`, `subtype`: `S`}
- {`name`: `Groß`, `type`: `O`, `subtype`: `S`}
- {`name`: `Riesig`, `type`: `O`, `subtype`: `S`}
- {`name`: `Narbe`, `type`: `O`, `subtype`: `CC`}
- {`name`: `Perücke`, `type`: `O`, `subtype`: `CC`}
- {`name`: `Tattoo`, `type`: `O`, `subtype`: `CC`}
- {`name`: `Siegelring`, `type`: `O`, `subtype`: `CC`}
- {`name`: `Leberfleck`, `type`: `O`, `subtype`: `CC`}

**4. times of crime:**
- {`name`: `Montag`, `type`: `TC`, `subtype`: `W`}
- {`name`: `Dienstag`, `type`: `TC`, `subtype`: `W`}
- {`name`: `Mittwoch`, `type`: `TC`, `subtype`: `W`}
- {`name`: `Donnerstag`, `type`: `TC`, `subtype`: `W`}
- {`name`: `Freitag`, `type`: `TC`, `subtype`: `W`}
- {`name`: `Samstag`, `type`: `TC`, `subtype`: `W`}
- {`name`: `Sonntag`, `type`: `TC`, `subtype`: `W`}
- {`name`: `am`, `type`: `TC`, `subtype`: `DE`}
- {`name`: `pm`, `type`: `TC`, `subtype`: `DE`}
- {`name`: `2`, `type`: `TC`, `subtype`: `TI`}
- {`name`: `4`, `type`: `TC`, `subtype`: `TI`}
- {`name`: `6`, `type`: `TC`, `subtype`: `TI`}
- {`name`: `8`, `type`: `TC`, `subtype`: `TI`}
- {`name`: `10`, `type`: `TC`, `subtype`: `TI`}
- {`name`: `12`, `type`: `TC`, `subtype`: `TI`}

**5. times of crime:**
- {`name`: `Automobil`, `type`: `ME`, `subtype`: `M`}
- {`name`: `Kutsche`, `type`: `ME`, `subtype`: `M`}
- {`name`: `Hochrad`, `type`: `ME`, `subtype`: `M`}
- {`name`: `Pferd`, `type`: `ME`, `subtype`: `M`}
- {`name`: `Schwarz`, `type`: `ME`, `subtype`: `CR`}
- {`name`: `Weiß`, `type`: `ME`, `subtype`: `CR`}
- {`name`: `Kastanienbraun`, `type`: `ME`, `subtype`: `CR`}
- {`name`: `Rostrot`, `type`: `ME`, `subtype`: `CR`}
- {`name`: `Norden`, `type`: `ME`, `subtype`: `ER`}
- {`name`: `Osten`, `type`: `ME`, `subtype`: `ER`}
- {`name`: `Süden`, `type`: `ME`, `subtype`: `ER`}
- {`name`: `Westen`, `type`: `ME`, `subtype`: `ER`}