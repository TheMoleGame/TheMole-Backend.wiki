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
- {name: Messer, type: W, subtype: O}
- {name: Axt, type: W, subtype: O}
- {name: Pistole, type: W, subtype: O}
- {name: Hammer, type: W, subtype: O}
- {name: Bronze, type: W, subtype: CR}
- {name: Kupfer, type: W, subtype: CR}
- {name: Messing, type: W, subtype: CR}
- {name: Silber, type: W, subtype: CR}
- {name: Neu, type: W, subtype: CN}
- {name: Gut, type: W, subtype: CN}
- {name: Abgenutzt, type: W, subtype: CN}

**2. weapons:**
- {name: Abgenutzt, type: W, subtype: CN}

def create_crime_scenes():
    crime_scenes = [
        # Location
        Evidence(name='See', evidence_type=EvidenceType.CRIME_SCENE, evidence_subtype=EvidenceSubtype.LOCATION),
        Evidence(name='Höhle', evidence_type=EvidenceType.CRIME_SCENE, evidence_subtype=EvidenceSubtype.LOCATION),
        Evidence(name='Schlachterei', evidence_type=EvidenceType.CRIME_SCENE, evidence_subtype=EvidenceSubtype.LOCATION),
        Evidence(name='Friedhof', evidence_type=EvidenceType.CRIME_SCENE, evidence_subtype=EvidenceSubtype.LOCATION),
        Evidence(name='Brücke', evidence_type=EvidenceType.CRIME_SCENE, evidence_subtype=EvidenceSubtype.LOCATION),
        Evidence(name='Kanalisation', evidence_type=EvidenceType.CRIME_SCENE, evidence_subtype=EvidenceSubtype.LOCATION),
        Evidence(name='Wald', evidence_type=EvidenceType.CRIME_SCENE, evidence_subtype=EvidenceSubtype.LOCATION),

        # Temperature
        Evidence(name='Eisig', evidence_type=EvidenceType.CRIME_SCENE, evidence_subtype=EvidenceSubtype.TEMPERATURE),
        Evidence(name='Kalt', evidence_type=EvidenceType.CRIME_SCENE, evidence_subtype=EvidenceSubtype.TEMPERATURE),
        Evidence(name='Heiß', evidence_type=EvidenceType.CRIME_SCENE, evidence_subtype=EvidenceSubtype.TEMPERATURE),
        Evidence(name='Schwül', evidence_type=EvidenceType.CRIME_SCENE, evidence_subtype=EvidenceSubtype.TEMPERATURE),

        # District
        Evidence(name='West End', evidence_type=EvidenceType.CRIME_SCENE, evidence_subtype=EvidenceSubtype.DISTRICT),
        Evidence(name='Westminster', evidence_type=EvidenceType.CRIME_SCENE, evidence_subtype=EvidenceSubtype.DISTRICT)
    ]

    for crime_scene in crime_scenes:
        crime_scene.save()


def create_offenders():
    offenders = [
        # Cloting
        Evidence(name='Mantel', evidence_type=EvidenceType.OFFENDER, evidence_subtype=EvidenceSubtype.CLOTHING),
        Evidence(name='Hut', evidence_type=EvidenceType.OFFENDER, evidence_subtype=EvidenceSubtype.CLOTHING),
        Evidence(name='Umhang', evidence_type=EvidenceType.OFFENDER, evidence_subtype=EvidenceSubtype.CLOTHING),
        Evidence(name='Anzug', evidence_type=EvidenceType.OFFENDER, evidence_subtype=EvidenceSubtype.CLOTHING),

        # Size
        Evidence(name='Winzig', evidence_type=EvidenceType.OFFENDER, evidence_subtype=EvidenceSubtype.SIZE),
        Evidence(name='Klein', evidence_type=EvidenceType.OFFENDER, evidence_subtype=EvidenceSubtype.SIZE),
        Evidence(name='Durchschnitt', evidence_type=EvidenceType.OFFENDER, evidence_subtype=EvidenceSubtype.SIZE),
        Evidence(name='Groß', evidence_type=EvidenceType.OFFENDER, evidence_subtype=EvidenceSubtype.SIZE),
        Evidence(name='Riesig', evidence_type=EvidenceType.OFFENDER, evidence_subtype=EvidenceSubtype.SIZE),

        # Characteristic
        Evidence(name='Narbe', evidence_type=EvidenceType.OFFENDER, evidence_subtype=EvidenceSubtype.CHARACTERISTIC),
        Evidence(name='Perücke', evidence_type=EvidenceType.OFFENDER, evidence_subtype=EvidenceSubtype.CHARACTERISTIC),
        Evidence(name='Tattoo', evidence_type=EvidenceType.OFFENDER, evidence_subtype=EvidenceSubtype.CHARACTERISTIC),
        Evidence(name='Siegelring', evidence_type=EvidenceType.OFFENDER, evidence_subtype=EvidenceSubtype.CHARACTERISTIC),
        Evidence(name='Leberfleck', evidence_type=EvidenceType.OFFENDER, evidence_subtype=EvidenceSubtype.CHARACTERISTIC)
    ]

    for offender in offenders:
        offender.save()


def create_time_of_crimes():
    time_of_crimes = [
        # Weekday
        Evidence(name='Montag', evidence_type=EvidenceType.TIME_OF_CRIME, evidence_subtype=EvidenceSubtype.WEEKDAY),
        Evidence(name='Dienstag', evidence_type=EvidenceType.TIME_OF_CRIME, evidence_subtype=EvidenceSubtype.WEEKDAY),
        Evidence(name='Mittwoch', evidence_type=EvidenceType.TIME_OF_CRIME, evidence_subtype=EvidenceSubtype.WEEKDAY),
        Evidence(name='Donnerstag', evidence_type=EvidenceType.TIME_OF_CRIME, evidence_subtype=EvidenceSubtype.WEEKDAY),
        Evidence(name='Freitag', evidence_type=EvidenceType.TIME_OF_CRIME, evidence_subtype=EvidenceSubtype.WEEKDAY),
        Evidence(name='Samstag', evidence_type=EvidenceType.TIME_OF_CRIME, evidence_subtype=EvidenceSubtype.WEEKDAY),
        Evidence(name='Sonntag', evidence_type=EvidenceType.TIME_OF_CRIME, evidence_subtype=EvidenceSubtype.WEEKDAY),

        # Weekday
        Evidence(name='am', evidence_type=EvidenceType.TIME_OF_CRIME, evidence_subtype=EvidenceSubtype.DAYTIME),
        Evidence(name='pm', evidence_type=EvidenceType.TIME_OF_CRIME, evidence_subtype=EvidenceSubtype.DAYTIME),

        # Time
        Evidence(name='2', evidence_type=EvidenceType.TIME_OF_CRIME, evidence_subtype=EvidenceSubtype.TIME),
        Evidence(name='4', evidence_type=EvidenceType.TIME_OF_CRIME, evidence_subtype=EvidenceSubtype.TIME),
        Evidence(name='6', evidence_type=EvidenceType.TIME_OF_CRIME, evidence_subtype=EvidenceSubtype.TIME),
        Evidence(name='8', evidence_type=EvidenceType.TIME_OF_CRIME, evidence_subtype=EvidenceSubtype.TIME),
        Evidence(name='10', evidence_type=EvidenceType.TIME_OF_CRIME, evidence_subtype=EvidenceSubtype.TIME),
        Evidence(name='12', evidence_type=EvidenceType.TIME_OF_CRIME, evidence_subtype=EvidenceSubtype.TIME)
    ]

    for time_of_crime in time_of_crimes:
        time_of_crime.save()


def create_means_of_escape():
    means_of_escape = [
        # Model
        Evidence(name='Automobil', evidence_type=EvidenceType.MEANS_OF_ESCAPE, evidence_subtype=EvidenceSubtype.MODEL),
        Evidence(name='Kutsche', evidence_type=EvidenceType.MEANS_OF_ESCAPE, evidence_subtype=EvidenceSubtype.MODEL),
        Evidence(name='Hochrad', evidence_type=EvidenceType.MEANS_OF_ESCAPE, evidence_subtype=EvidenceSubtype.MODEL),
        Evidence(name='Pferd', evidence_type=EvidenceType.MEANS_OF_ESCAPE, evidence_subtype=EvidenceSubtype.MODEL),

        # Color
        Evidence(name='Schwarz', evidence_type=EvidenceType.MEANS_OF_ESCAPE, evidence_subtype=EvidenceSubtype.COLOR),
        Evidence(name='Weiß', evidence_type=EvidenceType.MEANS_OF_ESCAPE, evidence_subtype=EvidenceSubtype.COLOR),
        Evidence(name='Kastanienbraun', evidence_type=EvidenceType.MEANS_OF_ESCAPE, evidence_subtype=EvidenceSubtype.COLOR),
        Evidence(name='Rostrot', evidence_type=EvidenceType.MEANS_OF_ESCAPE, evidence_subtype=EvidenceSubtype.COLOR),

        # Escape Route
        Evidence(name='Norden', evidence_type=EvidenceType.MEANS_OF_ESCAPE, evidence_subtype=EvidenceSubtype.ESCAPE_ROUTE),
        Evidence(name='Osten', evidence_type=EvidenceType.MEANS_OF_ESCAPE, evidence_subtype=EvidenceSubtype.ESCAPE_ROUTE),
        Evidence(name='Süden', evidence_type=EvidenceType.MEANS_OF_ESCAPE, evidence_subtype=EvidenceSubtype.ESCAPE_ROUTE),
        Evidence(name='Westen', evidence_type=EvidenceType.MEANS_OF_ESCAPE, evidence_subtype=EvidenceSubtype.ESCAPE_ROUTE),
    ]