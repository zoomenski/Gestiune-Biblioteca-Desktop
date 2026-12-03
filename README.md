# Gestiune-Biblioteca-Desktop

## 1. Descrierea proiectului

Gestiune Biblioteca Desktop este o aplicație destinată gestionării unei biblioteci. Aceasta permite evidența cărților, cititorilor și împrumuturilor.

## 2. Obiectivele aplicației

- Gestionarea cărților.
- Evidența cititorilor.
- Înregistrarea împrumuturilor.
- Evidența returnării cărților.

## 3. Structura proiectului

- `docs/` – documentația proiectului.
- `diagrams/` – diagrame UML.
- `prototype/` – prototipul aplicației.
- `README.md` – prezentarea proiectului.

## 4. Arhitectura modulară

```text
             APLICAȚIE DESKTOP
                     |
       +-------------+-------------+
       |             |             |
   Modul Cărți  Modul Cititori  Modul Împrumuturi
       |             |             |
       +-------------+-------------+
                     |
                Baza de date
```

## 5. Diagrama UML

```mermaid
classDiagram
    class Carte {
        int idCarte
        string titlu
        string autor
    }

    class Cititor {
        int idCititor
        string nume
        string prenume
    }

    class Imprumut {
        int idImprumut
        string dataImprumut
        string dataReturnare
    }

    Cititor "1" --> "*" Imprumut
    Carte "1" --> "*" Imprumut
```

## 6. Prototip Figma
  https://www.figma.com/design/7BsGv5Va7EEbepHPCLK2td/Untitled?node-id=0-1&t=gP0SIizshZTHP2Nk-1

## 7. Tehnologii utilizate

- Git
- GitHub
- Figma
- Markdown

## 8. Controlul versiunilor

- `main` – ramura principală.
- `feature-prototype-uml` – ramura pentru prototip și diagrama UML.

Modificările au fost integrate în ramura principală prin Pull Request.