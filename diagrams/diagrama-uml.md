Diagrama UML a aplicatiei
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