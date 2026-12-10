# Notizen
Code der Diagramms

## Use-Case-Diagram
```
usecase-beta
direction LR

actor Praxis
actor Administrator

systemBoundary CSV_System("CSV-Verarbeitungssystem")
    UC1("CSV-Dateien bereitstellen")
    UC2("CSV-Dateien einlesen")
    UC3("Daten validieren")
    UC4("Fehlerhafte Datensätze behandeln")
    UC5("Fehler protokollieren")
    UC6("Gültige Datensätze verarbeiten")
    UC7("Erinnerungsliste erstellen")
    UC8("Ergebnis exportieren")
end

Praxis --> UC1
Praxis --> UC2
Administrator --> UC7
Administrator --> UC8
Administrator --> UC5

UC2 ..> : include UC3
UC4 ..> : extend UC3
UC4 ..> : include UC5
UC7 ..> : include UC6
UC6 ..> : include UC3
UC7 ..> : include UC8
```

## Aktiva
```
swimlane-beta TB
  subgraph MA [Mitarbeiterin]
    S((" "))
    M1["CSV-Dateien ablegen und Programm starten"]
    M2["Fehlerprotokoll prüfen, Praxis informieren"]
  end

  subgraph PR [Programm]
    D1{"Datei vorhanden?"}
    P1["Fehlermeldung: Datei fehlt"]
    P2["Datensatz lesen und prüfen"]
    D2{"Datensatz gültig?"}
    P3["Datensatz übernehmen"]
    P4["Fehler protokollieren, überspringen"]
    D3{"Weitere Datensätze / Dateien?"}
    P5["Zusammenfassung und Menü anzeigen"]
    E((" "))
  end

  S --> M1 --> D1
  D1 -->|nein| P1 --> D3
  D1 -->|ja| P2 --> D2
  D2 -->|ja| P3 --> D3
  D2 -->|nein| P4 --> D3
  D3 -->|ja| D1
  D3 -->|nein| P5 --> M2 --> E

  classDef startNode fill:#000000,stroke:#000000,color:#000000;
  classDef endNode fill:#000000,stroke:#000000,stroke-width:4px,color:#000000;
  classDef decision fill:#FFF4D6,stroke:#8A6D1F,color:#000000;
  class S startNode;
  class E endNode;
  class D1,D2,D3 decision;
```

## Klassendiagram
```
classDiagram
    class Impfstoff{
        +ImpfstoffID
        -Description
        -Intervall_tage
        -Bestand
        -Mindestbestand
    }
    Impfstoff: +impfstoff(Description, Intervall_tage, Bestand, Mindestbestand)
    Impfstoff: +getDetails(ImpfstoffID)
    Impfstoff: +isAvailible(ImpfstoffID)


    class Patient{
        +PatientID
        -Nachname
        -Vorname
        -Geburtsdatum
        -Standort
    }
    Patient: +Patient(Nachname, Vorname, Geburtsdatum, Standort)
    Patient: +getDetails(PatientID)
    Patient: +search(Name)


    class Impfung{
        +ImpfID
        -PatientID
        -ImpfstoffID
        -Datum
        -charge
    }
    Impfung: +Impfung(PatientID, ImpfstoffID, Datum, Charge)
    Impfung: +getDetails(ImpfID)

    Patient "1" --> "0..*" Impfung : receives
    Impfstoff "1" --> "0..*" Impfung : used for
```
