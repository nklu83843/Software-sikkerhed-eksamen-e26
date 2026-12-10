I dit eksamensrepository (`Software-sikkerhed-eksamen-e26`) ligger der allerede en `.github/workflows`-mappe. Ved at udbygge workflow-filen dér samler du både **SCA** (`dotnet list package --vulnerable --include-transitive`), **SAST/taint-analyse** (`snyk code test`) og **automatiserede xUnit-tests** (`dotnet test`) i én samlet kvalitetsport efter princippet om **Fail-Fast**.

---

### Trin 1: Aktivér Snyk Code og gem `SNYK_TOKEN` i GitHub Secrets

1. **Aktivér Snyk Code på din konto:** Log ind på Snyk, gå til **Account Settings** (eller Organization Settings) og sørg for, at **Snyk Code** er slået til.
2. **Hent din API-nøgle:** Kopiér dit personlige **Auth Token** under *Account Settings* i Snyk.
3. **Gem nøglen som GitHub Secret:**
   * Gå ind i dit repository på GitHub.
   * Vælg **Settings** ➔ **Secrets and variables** ➔ **Actions**.
   * Klik på **New repository secret**.
   * **Name:** `SNYK_TOKEN`
   * **Secret:** Indsæt dit Snyk Auth Token, og klik **Add secret**.

*(Ifølge **Snyk User Docs** må API-nøglen aldrig skrives direkte i YAML-filen, men skal indlæses sikkert via miljøvariablen `${{ secrets.SNYK_TOKEN }}`).*

---

### Trin 2: Opret eller opdatér `.github/workflows/dotnet.yml`

Åbn filen `.github/workflows/dotnet.yml` i dit lokale repository (eller opret den, hvis du starter forfra), og indsæt nedenstående konfiguration, som kombinerer mønstrene fra **GitHub Docs**, **Safeguard.sh** og **Snyk User Docs**:

```yaml
name: .NET Security & Test Pipeline

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

jobs:
  security-and-test:
    runs-on: ubuntu-latest

    steps:
      # 1. Hent kildekoden fra GitHub
      - name: Checkout repository
        uses: actions/checkout@v4

      # 2. Opsæt .NET 8 SDK
      - name: Setup .NET 8
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '8.0.x'

      # 3. Gendan NuGet-afhængigheder (påkrævet før både build og sårbarhedsscanning)
      - name: Restore dependencies
        run: dotnet restore WebGoat.NET.sln

      # 4. KONTROL 1 (SCA): Scan direkte og transitive NuGet-pakker
      - name: Check for vulnerable NuGet packages (SCA)
        run: |
          dotnet list WebGoat.NET.sln package --vulnerable --include-transitive | tee vuln-output.txt
          if grep -q "has the following vulnerable packages" vuln-output.txt; then
            echo "::error::Sårbare NuGet-pakker fundet! Se loggen ovenfor."
            exit 1
          fi

      # 5. KONTROL 2 (SAST): Installer Snyk CLI og kør taint-analyse på egen kode
      - name: Setup Snyk CLI
        uses: snyk/actions/setup@master

      - name: Run Snyk Code taint analysis (SAST)
        run: snyk code test --severity-threshold=high
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}

      # 6. Byg løsningen i Release-tilstand
      - name: Build solution
        run: dotnet build WebGoat.NET.sln --no-restore --configuration Release

      # 7. KONTROL 3 (Unit Tests): Kør alle xUnit-tests (Normal, Boundary, Invalid, Extreme)
      - name: Run xUnit tests
        run: dotnet test WebGoat.NET.sln --no-build --configuration Release --verbosity normal
```

---

### Hvorfor er hvert sikkerhedstrin sat op sådan?

1. **Hvorfor `dotnet restore` før scanningen?**  
   Ifølge **Safeguard.sh** læser `dotnet list package --vulnerable --include-transitive` fra det færdigopslåede afhængighedstræ og ikke kun `.csproj`-filen. Hvis man glemmer `dotnet restore`, kan scanningen give et falsk negativt resultat uden transitive pakker.
2. **Hvorfor `grep` og `exit 1` på NuGet-scanningen?**  
   Selve kommandoen `dotnet list package --vulnerable --include-transitive` returnerer som standard exit-kode `0`, selvom den finder sårbarheder. Ved at fange sætningen `"has the following vulnerable packages"` og returnere `exit 1` (jf. **Safeguard.sh**), tvinger du GitHub Actions til at **fejle buildet** automatisk.
3. **Hvordan stopper `snyk code test` pipelinen?**  
   Ifølge **Snyk User Docs** returnerer `snyk code test` automatisk exit-kode `1`, når den finder sårbarheder, hvilket stopper pipelinen med det samme. Flaget `--severity-threshold=high` sikrer, at du kun blokerer buildet ved `High`-sårbarheder (hvis du også vil blokere ved `Medium`/`Low`, fjerner du blot flaget).
4. **Hvorfor `snyk/actions/setup@master`?**  
   Når du allerede sætter .NET 8 op med `actions/setup-dotnet@v4`, anbefaler **Snyk User Docs** at bruge `snyk/actions/setup@master`, så `dotnet`-kommandoerne og `snyk code test` deler samme miljø og runner.

---

### Trin 3: Push til GitHub og verificér kørslen

1. **Gem og push workflow-filen** fra roden af dit repository:
   ```bash
   git add .github/workflows/dotnet.yml
   git commit -m "CI/CD: Tilføj SCA (NuGet), SAST (Snyk Code) og xUnit tests"
   git push
   ```
2. **Se resultatet i GitHub:**  
   Gå til fanen **Actions** i dit repository på GitHub. Her kan du klikke på din kørsel (*".NET Security & Test Pipeline"*) og se de grønne flueben (eller præcis hvor pipelinen stopper, hvis en af kontrollerne slår ud).

---

### 🎓 Perspektiv
Med denne pipeline demonstrerer du i praksis:
* **ISO/IEC 27002:2022 pkt. 8.8 & 8.29:** Løbende, automatiseret styring af tekniske sårbarheder i tredjepartspakker (SCA) samt sikkerhedstestning af egen kildekode (SAST og unit tests).
* **Secure by Design (Kapitel 8):** At leverancepipelinen fungerer som et automatiseret sikkerhedsnet, der forhindrer sårbare afhængigheder, injection-datastrømme og brud på domæneinvarianter i at nå produktion.



Den bedste måde at bevise, at dine xUnit-tests fungerer som sikkerhedsnet i GitHub Actions, er ved at **simulere en menneskelig fejl (regression) i produktionskoden** – ikke i selve testkoden. Dermed demonstrerer du **regressionssikring** i praksis: At pipelinen automatisk fanger, hvis en udvikler ved en fejl fjerner en sikkerhedskontrol.

Her er den reneste fremgangsmåde, hvor du endda undgår at ødelægge din `main`-branch:

---

### Trin 1: Arbejd på en midlertidig branch (anbefales)
Da dit workflow kører på både `push` til `main` og `pull_request` mod `main`, kan du oprette en midlertidig test-branch og lave et Pull Request:

```bash
git checkout -b test/simuler-unit-test-fejl
```

*(Alternativt kan du lave ændringen direkte på `main` og rulle den tilbage lige bagefter med `git revert`, men en Pull Request er ekstra flot til eksamen, fordi du kan vise et blokeret merge).*

---

### Trin 2: Gennemtving en fejl i produktionskoden
Vælg **én** af disse to små ændringer, der direkte genindfører en af de prioriterede sårbarheder:

#### Mulighed A: Genindfør *Anti-Hamlet* i `Quantity.cs` (AC-08) — **Stærkest til eksamen**
Åbn `Quantity.cs`, og udkommentér midlertidigt kontrollen af den nedre grænse i konstruktøren:

```csharp
// MIDLERTIDIG FEJL FOR AT TESTE CI/CD:
// if (value < MinValue)
// {
//     throw new ArgumentOutOfRangeException(...);
// }
```
* **Hvad sker der?** Nu accepterer `Quantity` igen negative tal som `-2` uden at kaste en `ArgumentOutOfRangeException`. Når pipelinen kører `dotnet test`, vil `QuantityTests` (`Constructor_WithInvalidValues_ThrowsArgumentOutOfRangeException`) øjeblikkeligt lyse rødt og stoppe buildet.

#### Mulighed B: Genindfør specialtegn i `ShipName.cs` (AC-09)
Åbn `ShipName.cs`, og udkommentér midlertidigt allow-list regex-tjekket i konstruktøren:

```csharp
// MIDLERTIDIG FEJL FOR AT TESTE CI/CD:
// if (!ValidNamePattern.IsMatch(trimmedValue))
// {
//     throw new ArgumentException(...);
// }
```
* **Hvad sker der?** Nu slipper SQL Injection-payloads som `' OR '1'='1` igennem, og `ShipNameTests` fejler med det samme.

---

### Trin 3: Push til GitHub og se pipelinen stoppe
1. Commit og push din ændring til GitHub:
   ```bash
   git add .
   git commit -m "Test: Simuler regression i Quantity for at verificere CI/CD gate"
   git push -u origin test/simuler-unit-test-fejl
   ```
2. Opret et **Pull Request** på GitHub mod `main` (hvis du brugte en branch), og gå ind under fanen **Actions**.
3. Her vil du nu se, at **Restore**, **SCA** (`dotnet list package --vulnerable --include-transitive`), **SAST** (`snyk code test`) og **Build** går igennem med grønt, men at trinnet **`Run xUnit tests`** fejler med et rødt kryds og stopper pipelinen (*Fail-Fast*).
4. **Tip til eksamen:** Tag et **screenshot** af den fejlede kørsel i GitHub Actions og af fejludskriften fra `dotnet test`-trinnet – så har du konkret dokumentation at vise censor, uden at du skal rode med live-commits under eksaminationen.

---

### Trin 4: Ryd pænt op efter testen
Når du har set (og eventuelt dokumenteret) den røde kørsel, ruller du tilbage, så din kodebase igen er 100 % sikker:

* **Hvis du brugte en test-branch:**
  Luk dit Pull Request uden at merge, skift tilbage til `main`, og slet test-branchen:
  ```bash
  git checkout main
  git branch -D test/simuler-unit-test-fejl
  git push origin --delete test/simuler-unit-test-fejl
  ```
* **Hvis du gjorde det direkte på `main`:**
  Fjern udkommenteringen igen (eller kør `git revert HEAD`), og push, så dit seneste commit på `main` igen viser grønne flueben i **Actions**.

---
