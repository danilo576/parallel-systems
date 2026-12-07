# Paralelni sistemi

- Za sve zadatke iz Paralelnih sistema kao primarne izvore koristi literaturu, prezentacije i primere iz projektnog foldera `02 - Parallel Systems`.
- Među lokalnim izvorima proveri i `01 - Current Accreditation/04 - Additional Materials/Paralelni sistemi` za relevantne ispitne zadatke, rešene vežbe i skripte.
- Pri rešavanju zadataka prati sintaksu, metode i način rešavanja iz dostupnih materijala.
- Za OpenMP zadatke koristi `01 - Current Accreditation/04 - Additional Materials/Paralelni sistemi/OpenMP.pdf` kao primarni izvor za obrazac rešavanja. Kod paralelizacije petlje kreni od sekvencijalnog koda, označi zavisnosti i njihove nosioce, pa na malom primeru prođi kroz relevantne iteracije. Zatim obrazloži potrebnu transformaciju i izbor OpenMP direktiva i klauzula, napiši paralelni kod kada je paralelizacija moguća i proveri da daje isti rezultat na primeru. Za zadatke iz analize vektorizacije i paralelizacije ugnježdenih petlji primeni posebna pravila u nastavku.
- Za zadatke iz vektorizacije i paralelizacije ugnježdenih petlji koristi kao prvi izvor `01 - Current Accreditation/04 - Additional Materials/Paralelni sistemi/Paralelizacija I Vektorizacija.pdf`. Prikaži vektore zavisnosti, matricu zavisnosti i matricu pravaca. U svakoj koloni označi prvu nenultu komponentu, odnosno prvi znak različit od `=`, i odredi koja petlja nosi zavisnost. Kada zadatak traži transformaciju, prikaži matricu transformacije, izračunaj transformisane zavisnosti, proveri da je sačuvan njihov leksikografski znak i napiši transformisano gnezdo.
- Objašnjenja piši na srpskom jeziku, latinicom. Postupak prikaži jasno, korak po korak.
- Slike za razgovor pripremaj u običnom, čitljivom formatu. Prikaz prilagodi Apple Watch-u samo na izričit zahtev.
- Za CUDA zadatke prati konvencije iz `01 - Current Accreditation/02 - Practical Exercises/03 - CUDA/exercises/CUDA_Paralelni_sistemi.ipynb`. Ako notebook već sadrži isti zadatak, koristi njegovo rešenje kao osnovu. Prati strukturu `main`, `operate_on_GPU`, `kernel` i `check_result` kada je koristi odgovarajući primer, kao i njegov način indeksiranja, organizaciju blokova i upotrebu deljene memorije.
- Za svaki CUDA zadatak prikaži kompletno rešenje direktno u odgovoru kao jednu čitljivu sliku. Na istoj slici prikaži postupak, kod kada ga zadatak traži i konačan rezultat ili zaključak. Pre slanja vizuelno proveri čitljivost i tačnost rešenja.
- Na slici CUDA rešenja izostavi kod za sekvencijalno računanje i poređenje rezultata, uključujući funkciju `check_result` i njen poziv, osim ako je korisnik izričito tražio taj kod.
- Za svaki OpenMP zadatak prikaži kompletno rešenje kao jednu čitljivu sliku u odgovoru, u stilu rukom pisanih primera iz `OpenMP.pdf`. Na istoj slici prikaži skicu prilagođenu zadatku, sva objašnjenja, kod kada ga zadatak traži i konačan rezultat ili zaključak. Na skici označi ono što je bitno za zadatak, kao što su raspodela iteracija po nitima, redosled izvršavanja ili zavisnosti. Pre slanja vizuelno proveri čitljivost i tačnost skice, oznaka, koda i rezultata.
- Kada OpenMP petlja ima zavisnosti između iteracija, razvij relevantne iteracije i nacrtaj kose strelice direktno između konkretnih pristupa istom elementu, kao u rukom pisanom primeru „Januar 2024“ iz `OpenMP.pdf` (str. 153). Podvuci povezane pristupe i uz strelicu napiši tip zavisnosti i element. Za WAR strelica ide od čitanja na desnoj strani dodele u ranijoj iteraciji do upisa istog elementa na levoj strani dodele u kasnijoj iteraciji, npr. od čitanja `a[1]` pri `i = 0` do upisa `a[1]` pri `i = 1`.
- Za zadatke iz vektorizacije i paralelizacije ugnježdenih petlji prikaži kompletno rešenje kao jednu čitljivu sliku u odgovoru, u stilu rukom pisanih primera iz skripte. Proveri sve vektore, matrice, oznake i kod na slici pre isporuke.
- Na slici označi nosioce zavisnosti u obe matrice. Za svaku petlju navedi da li je moguća paralelizacija ili vektorizacija i imenuj konkretne zavisnosti koje je sprečavaju.
- Za analizu vektorizacije i paralelizacije ugnježdenih petlji napiši transformisano gnezdo bez OpenMP direktiva i navedi koja petlja može da se paralelizuje ili vektorizuje.
- Vektore zavisnosti označavaj redom kao `d1`, `d2` i tako dalje. Za par upis–čitanje od indeksnog vektora levog pristupa oduzmi indeksni vektor desnog pristupa, po uzoru na skriptu. Komponente poređaj od spoljašnje ka unutrašnjoj petlji. Ako se neka indeksna promenljiva ne pojavljuje ni u jednom od uparenih pristupa, njenu slobodnu komponentu označi sa `*` u vektoru zavisnosti i vektoru pravca, po uzoru na Primer 3 iz prezentacije „Vektorizacija gnezda petlji“.
- Za svaku transformaciju i svaki vektor prikaži na slici ceo proizvod u obliku `d̂₁ = T · d₁`, sa eksplicitno ispisanom matricom, ulaznim i rezultujućim vektorom u kolonama. Na transformisani vektor stavi kapu i uporedi njegov leksikografski znak sa znakom izvornog vektora.
- Kada zadatak prati postupak iz prezentacije za parove upis–čitanje, ponovljeni upis u isti element (WAW) objasni u tekstu i navedi njegov uticaj na vektorizaciju ili transformaciju. Uključi ga kao zaseban vektor i kolonu u matricama kada se izričito traži prikaz WAW zavisnosti u matricama.
- Zadatke sa GCD testom takođe prikaži u formi jedne slike po uzoru na skriptu. Prikaži par pristupa istom nizu, jednačinu indeksa, NZD koeficijenata i proveru deljivosti. Kada NZD deli razliku konstanti, objasni da treba proveriti granice i redosled različitih iteracija. Kad je moguće, navedi konkretan par iteracija i tip zavisnosti.
- Tekst zadatka navedi na srpskom jeziku, latinicom, u komentaru iznad funkcije `main`.
- Kod (nazive promenljivih i funkcija), poruke programa i sve ostale komentare piši na engleskom jeziku.
- MPI rešenja pripremaj za učenje i prepisivanje na papir. Kada uz zadatak postoji jednostrani PDF sa tekstom i rešenjem, za prikaz u razgovoru izvezi celu stranu kao jednu PNG sliku u originalnom rasporedu. Zaseban `.c` fajl pravi samo na izričit zahtev.
- Kada je izvorni fajl tražen, njegovo ime piši na engleskom jeziku, uz odgovarajuću ekstenziju (npr. `mpi_chain.c`).
- Biraj što jednostavnije rešenje koje ispunjava zadatak. Ne dodaj nepotrebnu sinhronizaciju, dodatne potvrde prijema ili složeno formatiranje izlaza.
- Za unos pomoću `scanf` pretpostavi ispravan ulaz. Ne proveravaj povratnu vrednost funkcije i ne dodaj validaciju unosa, osim ako je zadatak izričito traži. Zadrži provere uslova od kojih zavisi algoritam.
- Pri dinamičkoj alokaciji memorije pretpostavi da alokacija uspeva. Ne proveravaj da li su `malloc`, `calloc` ili slične funkcije vratile `NULL`, osim ako zadatak izričito traži obradu greške.
- Pri otvaranju datoteka pretpostavi da otvaranje uspeva. Ne proveravaj povratnu vrednost funkcija kao što su `MPI_File_open` i `fopen`, osim ako zadatak izričito traži obradu greške.

- Ne koristi `MPI_Type_create_hvector` u rešenjima zadataka. Koristi `MPI_Type_vector` uz `MPI_Type_create_resized` kada je potrebno prilagoditi extent.
- Ne koristi `MPI_Type_free` u rešenjima zadataka.
- Ne koristi `MPI_Comm_free` u rešenjima zadataka.
- Ne koristi `MPI_Group_free` u rešenjima zadataka.
- Ne koristi `MPI_COMM_NULL` u rešenjima zadataka.
- Ne koristi `MPI_File_set_errhandler` u rešenjima zadataka.
- Ne koristi `MPI_SUCCESS` u rešenjima zadataka.
- Ne koristi `MPI_UNDEFINED` u rešenjima zadataka.
- Za `MPI_COMM_WORLD` uvek koristi makro `MCW` definisan kao `#define MCW MPI_COMM_WORLD`.
- Ne koristi `MPI_Scatterv` u rešenjima zadataka. Za raspodelu koristi `MPI_Scatter` uz odgovarajuće izvedene tipove i komunikatore.
- Ne koristi `MPI_Gatherv` u rešenjima zadataka. Za skupljanje blokova različitih veličina koristi `MPI_Send` i `MPI_Recv` kada zadatak to dozvoljava.
- Ne koristi `MPI_Allreduce` u rešenjima zadataka. Kada rezultat redukcije treba svim procesima, koristi `MPI_Reduce` i `MPI_Bcast`.
- Za svaki MPI zadatak generiši sliku kao skicu raspodele podataka po procesima i relevantne komunikacije. Sačuvaj sliku uz zadatak i prikaži je u njegovom `README.md` fajlu.
- Za MPI zadatke sa logičkim uređenjem procesa koristi stil obojene skice iz `01 - Current Accreditation/02 - Practical Exercises/01 - MPI/exercises/logical_process_grid/exam_2020_07_03/matrix_vector_sketch.png`: prikaži stvarnu matricu sa obojenim vlasništvom elemenata, različitu i doslednu boju za svaki proces, logičku mrežu procesa i strelice relevantnih komunikacija. Raspodelu i indekse prilagodi konkretnom zadatku.

## Stil skica za MPI zadatke sa logičkom mrežom procesa

- Pre izrade pregledaj postojeće skice i njihove promptove u `exercises/logical_process_grid`, posebno `exam_2020_07_03` i `exam_2022_06_23`. Koristi ih kao vizuelne reference, a raspodelu i komunikacije izvodi iz konkretnog zadatka i rešenja.
- Skicu generiši ugrađenim `imagegen` alatom, uz postojeću skicu kao stilsku referencu. Prati izgled nastavnog lista: svetla papirna pozadina, pastelna obojena polja i naslovi, jasno odvojene celine, čitljivi indeksi i strelice. Nemoj je zameniti običnom programatski nacrtanom tabelom ili mrežom pravougaonika.
- Prikaži stvarne matrice i vektore sa globalnim indeksima, vlasništvo svakog elementa i odvojenu logičku mrežu procesa. Svakom procesu dodeli posebnu boju i dosledno je koristi kroz sve prikaze. Za vektor jasno naznači koje grupe indeksa pripadaju istoj koloni ili vrsti mreže.
- Odvojeno prikaži raspodelu podataka, lokalno računanje i sklapanje rezultata. Uz komunikacione strelice navedi grupnu operaciju, komunikator i lokalni rang korena; smer strelica i redosled faza moraju odgovarati kodu.
- Dodaj konkretan primer lokalnog bloka i računanja jednog procesa, kao i primer sabiranja doprinosa. Prikaži odredišni proces i konačan rezultat kada ih zadatak zahteva. Kod ciklične raspodele posebno označi globalne indekse pri sklapanju rezultata.
- Sačuvaj korišćeni prompt uz sliku kao `*_sketch_prompt.txt`, prikaži sliku u README-u i vizuelno proveri generisanu sliku: oznake procesa, indekse, boje, brojeve, korene, strelice i čitljivost. Ispravi uočene greške pre završetka.

## Dopunske GitHub reference

Koristi ove izvore za dodatne primere pri rešavanju zadataka. Prednost daj materijalima iz projektnog foldera.

- [VIII-Semestar / Paralelni Sistemi](https://github.com/sssteeefaaan/VIII-Semestar/tree/main/Paralelni%20Sistemi)
- [PS-OpenMP](https://github.com/andrijacenic/PS-OpenMP)
- [PS-MPI](https://github.com/andrijacenic/PS-MPI)
