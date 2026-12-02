# KözösKassza

Webalkalmazás baráti társaságok és lakótársak közös kiadásainak igazságos elosztására.
Mindenki rögzíti, mit fizetett. Az alkalmazás kiszámolja, ki kinek mennyivel tartozik,
és a lehető legkevesebb átutalással rendezi a tartozásokat.

**Élő verzió:** https://kozoskassza.onrender.com

> Az ingyenes Render szerver 15 perc tétlenség után elalszik. Ilyenkor az első betöltés kb. 40 másodpercig tarthat.

## Funkciók

- **Kiadások rögzítése:** megnevezés, összeg, fizető, kategória és pénznem (HUF, EUR, USD)
- **Rugalmas megosztás:** egyenlően, százalékosan, fix összeggel vagy részarányban
- **Tartozás-egyszerűsítés:** mohó algoritmus, minimális számú átutalás, pénznemenként külön
- **Csoportok:** külön kassza minden társaságnak, csatlakozás meghívó kóddal vagy linkkel
- **Ismétlődő kiadások:** albérlet, előfizetés stb. automatikus havi rögzítése
- **Rendezések:** a „Megkaptam” gombbal rendezett tartozások, visszakereshető előzményekkel
- **Statisztika:** összesítők, ki mennyit fizetett, kategóriák szerinti bontás
- **Fiókok:** regisztráció, belépés, BCrypt jelszó-hash, 15 perces munkamenet
- **Felület:** világos és sötét téma, kereső, szűrők, mobilon is használható

## Technológiák

| Réteg | Technológia |
|---|---|
| Backend | Java 22, Spring Boot 4.1.2 (Web MVC, Data JPA), Lombok |
| Adatbázis | Neon PostgreSQL (felhő), H2 (helyi teszteléshez) |
| Frontend | HTML, CSS, JavaScript (fetch API) |
| Tesztek | JUnit 5, Mockito |
| Üzemeltetés | Docker (kétlépcsős build), Render |

## Projektstruktúra

```
src/main/java/hu/unideb/inf/szoftverfejlesztes/
├── config/       # bejelentkezés-ellenőrzés (AuthInterceptor), munkamenet, demó adatok
├── controller/   # REST végpontok (/api/auth, /api/groups, /api/...)
├── model/        # JPA entitások (User, Expense, ExpenseGroup, Debt, Settlement, ...)
├── repository/   # Spring Data JPA repository-k
└── services/     # üzleti logika (DebtService, ShareCalculator, RecurringExpenseService, ...)
src/main/resources/static/   # a webes felület (index, groups, history, stats, login)
```

## Futtatás helyben

**Követelmények:** JDK 22 (a Maven wrapper a repóban van).

1. Hozd létre a `src/main/resources/application-local.properties` fájlt az adatbázis-jelszóval:
   ```properties
   spring.datasource.password=<neon-jelszó>
   ```
   Ezt a fájlt a `.gitignore` kizárja, **soha ne töltsd fel**.

2. Indítsd el az alkalmazást:
   ```bash
   ./mvnw spring-boot:run
   ```

3. Nyisd meg: http://localhost:8080

**Neon nélkül, helyi H2 adatbázissal:**
```bash
./mvnw -DskipTests package
java -jar target/KozosKassza-0.0.1-SNAPSHOT.jar \
  --spring.datasource.url=jdbc:h2:mem:demo \
  --spring.datasource.driver-class-name=org.h2.Driver \
  --spring.datasource.username=sa --spring.datasource.password= \
  --spring.jpa.hibernate.ddl-auto=create-drop
```

Üres adatbázisnál az alkalmazás induláskor bemutató adatokat tölt be
(`kozoskassza.demo-data.enabled=true`).

## Tesztek

```bash
./mvnw test
```

## Telepítés (Render)

- A Render a `main` ágra érkező minden push után a `Dockerfile` alapján újraépíti és újraindítja az alkalmazást.
- A port a Render `PORT` környezeti változójából jön (`server.port=${PORT:8080}`).
- Az adatbázis-jelszót a Renderen a `SPRING_DATASOURCE_PASSWORD` titkos környezeti változó adja, a kódban nincs benne.

## Csapat

| Név | GitHub | Fő terület |
|---|---|---|
| Halmi Zoltán | Zoli | Frontend, átállás Spring Boot webalkalmazásra, fiókok, csoportok, statisztika |
| Kucsera Levente | DrCukor | Repó-gazda, első adatmodell, Neon PostgreSQL, Docker és Render |
| Kemény Ádám | adamkemeny | Üzleti logika, tartozásszámítás, megosztási módok, unit tesztek |
| Szalanics Dávid | szadavgu | Dokumentáció |

## Munkamenet

Minden feladat külön ágon készült, és pull requesten keresztül került a `main` ágba.
A `main` mindig a működő, éppen telepített verzió.
