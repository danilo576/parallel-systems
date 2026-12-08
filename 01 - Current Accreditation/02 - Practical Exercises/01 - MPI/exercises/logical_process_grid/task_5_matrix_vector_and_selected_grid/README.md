# Zadatak 5 — MPI

## a) Matrica i vektori

![Raspodela vrsta i kompletno rešenje zadatka 5a](mpi_5a.png)

## b) Prosek preko označenih procesa

![Mreža procesa i kompletno rešenje zadatka 5b](mpi_5b.png)

## Zajednička skica komunikacije

![Primer raspodele, lokalnog računanja i komunikacije za oba podzadatka](mpi_sketch.png)

Posle `MPI_Allgather` svaki označeni proces ima listu svih lokalnih maksimuma, iz koje određuje najveći element i njegovog vlasnika.
