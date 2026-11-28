# Equipment Reservation — ERS vežbe 5–8

Primer za vežbe iz razvoja softvera uz AI agenta. Aplikacija rezerviše opremu kroz isti poslovni model, Console UI i HTTP API, a oko nje je postavljen kontrolisan AI razvojni tok: projektna pravila, skill-ovi, MCP server, guardrails, hook-ovi i evaluacije. Agent je [Kova](https://github.com/owlCoder/kova), VS Code ekstenzija koja radi sa lokalnim modelom (Ollama) ili sa besplatnim modelom preko OpenRouter-a.

| Vežba | Tema | Deo primera |
|---|---|---|
| 5 | Integracija modula i ugovori | `Application`, `Infrastructure`, `Api`, `ConsoleUi` |
| 6 | Kontrolisan razvoj uz AI | [Projektna pravila](<AGENTS.md>), [.kova/](<.kova/>), [evidencija odluka](<.ai/AI_USAGE.md>) |
| 7 | MCP | [Mcp](<src/Mcp/>) |
| 8 | Hooks, guardrails i evaluacije | [Guardrails](<src/Guardrails/>), [evals](<evals/README.md>) |

## 1. Šta je potrebno

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [VS Code](https://code.visualstudio.com/) 1.100 ili noviji
- [Node.js](https://nodejs.org/) (za audit hook)
- [Git](https://git-scm.com/)
- Kova ekstenzija `owlcoder.kova-local`: u VS Code-u **Extensions** → potražiti „Kova“, ili preuzeti `.vsix` sa [Kova releases](https://github.com/owlCoder/kova/releases/latest) i pokrenuti **Extensions: Install from VSIX…**
- AI model: lokalni preko Ollama ([2A](#2a-ollama--lokalni-model-preporučeno)) ili besplatni preko OpenRouter-a ([2B](#2b-openrouter--besplatni-cloud-modeli))

## 2. Preuzimanje i build

```bash
git clone https://github.com/owlCoder/ers-equipment-reservation.git
cd ers-equipment-reservation
dotnet build EquipmentReservation.sln --configuration Release
dotnet test EquipmentReservation.sln --configuration Release --no-build
```

Build mora biti u **Release** konfiguraciji. Kova pokreće guardrail i MCP server sa `--configuration Release --no-build`; bez Release build-a agent ne može da pozove nijedan alat. Kada se folder otvori u VS Code-u, task **ERS: Release build** iz [.vscode/tasks.json](<.vscode/tasks.json>) radi build automatski ako VS Code dozvoli automatske task-ove; u suprotnom ga pokrenuti sa **Tasks: Run Build Task** (Cmd/Ctrl+Shift+B).

Otvoriti folder u VS Code-u (**File → Open Folder…**) i potvrditi da je workspace pouzdan (**Trust**). Kova pokreće MCP server i hook-ove iz ovog foldera.

## 2A. Ollama — lokalni model (preporučeno)

Besplatno, bez naloga, bez limita zahteva i radi bez interneta. Kod se ne šalje nikome.

1. Instalirati Ollama sa [ollama.com/download](https://ollama.com/download) i pokrenuti ga.
2. Preuzeti model (oko 2,5 GB):

   ```bash
   ollama pull qwen3:4b
   ```

3. U VS Code-u pokrenuti **Kova: Open Chat** (Cmd/Ctrl+Alt+K) → **Setup** → **Ollama** → endpoint `http://127.0.0.1:11434` → model `qwen3:4b`.
4. U chatu uključiti **Thinking**. Bez toga Qwen3 ne poziva alate pouzdano.

`qwen3:4b` radi na računaru sa 8 GB RAM-a; sa 16 GB može i `qwen3:8b`, koji preciznije poziva alate. Na računaru sa 8 GB, ako je sporo, u **Kova: Open Settings** smanjiti Ollama kontekst na 16384 tokena.

## 2B. OpenRouter — besplatni cloud modeli

Za računare na kojima lokalni model radi presporo. Potreban je internet, a kod koji agent čita šalje se provajderu.

1. Napraviti nalog na [openrouter.ai](https://openrouter.ai/).
2. **Settings → Keys → Create Key**. Ključ počinje sa `sk-or-v1-`; kopirati ga.
3. U VS Code-u pokrenuti **Kova: Set Up AI Provider** → **OpenRouter** → potvrditi endpoint `https://openrouter.ai/api/v1` → nalepiti ključ.
4. Izabrati besplatan model sa sufiksom `:free` koji podržava pozive alata, na primer `nvidia/nemotron-3.5-lightning:free`. Spisak besplatnih modela: [openrouter.ai/models?max_price=0](https://openrouter.ai/models?max_price=0).

Ključ se čuva u VS Code SecretStorage, nikad u `settings.json`. Ne deliti ga i ne slati u chat.

Šta treba znati o besplatnim modelima:

- Limit je oko 20 zahteva u minuti i 50 dnevno (1.000 dnevno posle jednokratne uplate od $10). Jedno pitanje agentu troši više zahteva, jer svaki poziv alata ide ka modelu.
- Besplatni zahtevi čekaju u redu, pa odgovor često stiže tek za 1–3 minuta.
- Ako model ne radi ili je zauzet, izabrati drugi `:free` model.
- Kova u listi prikazuje samo prvih 200 modela. Ako se željeni model ne vidi, u korisnički `settings.json` upisati:

  ```json
  "kova.openaiCompatible.model": "google/gemma-4-31b-it:free",
  "kova.openaiCompatible.discoverModels": false
  ```

Groq i slični besplatni planovi sa malim limitom tokena po minutu nisu pogodni za agenta: stalno vraćaju rate limit.

## 3. Rad sa Kova

Kova automatski učitava [AGENTS.md](<AGENTS.md>) u svaki upit, a skill-ovi iz [.kova/skills/](<.kova/skills/>) se biraju u padajućem meniju **Skill** iznad polja za unos. Posle dodavanja novog skill-a pokrenuti **Developer: Reload Window**.

| Mod (Shift+Tab) | Šta agent sme |
|---|---|
| **Plan** | Samo čitanje; bez izmena i komandi. |
| **Manual** (Ask before changes) | Čita slobodno; svaka izmena i komanda traži odobrenje. |
| **Edit** | Menja datoteke; komande traže odobrenje. |
| **Auto** | Menja datoteke i pokreće komande sa liste dozvoljenih. |

Preporučeni tok za jednu izmenu:

1. **Analiza** — skill `architecture-review`, mod **Plan**: `Opiši uticaj zahteva „...“ na slojeve i predloži plan.`
2. **Implementacija** — skill `implement-approved-plan`, mod **Manual**: `Implementiraj usvojeni plan.` Pregledati svaki diff pre odobrenja.
3. **Pregled** — skill `review-pull-request`, mod **Manual**: `Pregledaj moje izmene prema AGENTS.md i pokreni testove.`
4. **Evidencija** — zapisati prihvaćene i odbijene predloge u [.ai/AI_USAGE.md](<.ai/AI_USAGE.md>).

Saveti:

- Pitati konkretno i priložiti datoteku sa `@putanja`, na primer `@src/Infrastructure/Inventory/InMemoryInventoryModule.cs`. Agent tada ne mora sam da pretražuje projekat.
- Pre pregleda izmena pokrenuti `git add -N .`. MCP alat `get_git_diff` izvršava `git diff`, koji ne vidi nove datoteke dok nisu prijavljene git-u.
- Odgovor modela proveriti u kodu. Model zna da citira pogrešnu liniju ili predloži nešto što AGENTS.md zabranjuje (npr. `throw`); takav predlog se odbija i beleži.
- **New conversation** (`/clear`) posle promene modela ili podešavanja.

## 4. Rešavanje problema

| Simptom | Uzrok i rešenje |
|---|---|
| Svaki alat je blokiran: `ERS guardrail: ... No such file or directory` | Nema Release build-a. Pokrenuti **ERS: Release build** (Cmd/Ctrl+Shift+B). |
| `McpServerFailed` | Isti uzrok: MCP server se pokreće sa `--no-build`. |
| Ollama: `connection refused` ili nema modela u listi | Ollama nije pokrenut ili model nije preuzet: pokrenuti Ollama i `ollama pull qwen3:4b`. |
| Ollama model odgovara, ali ne poziva alate | Uključiti **Thinking** u chatu. |
| `Cannot convert argument to a ByteString ... greater than 255` | Umesto API ključa nalepljen je drugi tekst (sa slovima kao što je `č`). Ponovo pokrenuti **Kova: Set Provider API Key** i nalepiti samo ključ. |
| `HTTP 401` | Pogrešan ili obrisan API ključ. |
| Model se ne vidi u listi modela | Kova prikazuje samo prvih 200 modela; upisati model ručno (videti [2B](#2b-openrouter--besplatni-cloud-modeli)). |
| `HTTP 429` ili stalni rate limit | Limit besplatnog plana. Sačekati, izabrati drugi `:free` model ili preći na Ollama. |
| Dugo stoji na „Writing…“ | Besplatni modeli čekaju u redu, a razmišljanje modela se ne prikazuje. Sačekati 1–3 minuta ili suziti upit. |
| Odgovor se prekida pre poziva alata | Premali izlazni budžet; [.vscode/settings.json](<.vscode/settings.json>) postavlja `kova.context.reservedOutputTokens` na 4096. |
| `get_git_diff` vraća „Not a git repository“ | Projekat nije kloniran preko git-a: `git init`, pa početni commit. |

## MCP i guardrails

[.kova/mcp.json](<.kova/mcp.json>) povezuje stdio MCP server. Alati su `get_project_structure`, `get_git_diff` i `run_unit_tests`; resources `project://instructions` i `project://readme` namenjeni su klijentima koji ih podržavaju. Server ograničava putanje na projektni direktorijum i izvršava unapred definisane komande. Test alat pokreće proces i zahteva odobrenje u Kova; nije dostupan u režimu Plan.

Ručno pokretanje servera: `dotnet run --project src/Mcp`.

`Guardrails` obrađuje JSON događaj sa stdin-a: kod `0` dozvoljava poziv, a `2` ga blokira. Neispravan ulaz, pristup secret datotekama i destruktivne komande se blokiraju. Povezivanje je u [.vscode/settings.json](<.vscode/settings.json>) i [.kova/hooks.json](<.kova/hooks.json>); [audit hook](<scripts/kova-audit.mjs>) beleži događaje, bez odobravanja poziva.

[Evaluacioni scenariji](<evals/README.md>) proveravaju ponašanje agenta. Ocenu donosi član tima; `AiWorkflowArtifactsTests` proverava strukturu artefakata. Obim studentskog projekta i kontrolne tačke određuju dokumenti predmeta.

## Aplikacija

### Arhitektura

`Domain` sadrži entitete i poslovna pravila (rezervacije i inventar). `Application` sadrži komande, upite, rezultate use-case-ova, validatore i orkestraciju; direktorijum `Application/Interfaces` sadrži isključivo interfejse. API DTO tipovi su u `Api/Dtos`, kao detalji HTTP adaptera. `Application/Results` sadrži samo tehnički rezultat preuzimanja zaključavanja, jer `IAsyncDisposable` nije domenski koncept. `Infrastructure` implementira portove; `Api` i `ConsoleUi` mapiraju ulaz i sklapaju zavisnosti. `Mcp` i `Guardrails` služe razvoju i ne ulaze u poslovno jezgro.

`InventoryReservationService` proverava raspoloživu količinu. `CreateReservationHandler` orkestrira rezervaciju preko write porta `IInventoryModule`; čitanje koristi `IInventoryReadModel`. `RequestId` je idempotency key, a `IReservationRequestLock` štiti istovremene pozive za isti zahtev. Isti ključ sa različitim podacima vraća `RequestPayloadMismatch`; posle neuspešnog upisa u memorijski repozitorijum pokušava se kompenzacija zaliha. Ako kompenzacija ne uspe, vraća se `InventoryCompensationFailed` umesto tvrdnje da su zalihe oporavljene.

Testovi pokrivaju poslovna pravila, validaciju, idempotentnost, konkurentne zahteve, granice arhitekture i ponašanje razvojnih alata.

### Pokretanje

```bash
dotnet run --project src/ConsoleUi
dotnet run --project src/Api
```

Pokrenuti željeni adapter. Za API koristiti URL ispisan u terminalu. Dostupni su `GET /`, `GET /health`, `GET /inventory/{equipmentId}` i `POST /reservations`.

Primer tela zahteva za `POST /reservations`:

```json
{
  "requestId": "22222222-2222-2222-2222-222222222222",
  "equipmentId": "11111111-1111-1111-1111-111111111111",
  "studentId": "33333333-3333-3333-3333-333333333333",
  "quantity": 2
}
```

| Ishod | Značenje | HTTP |
|---|---|---|
| `Confirmed` | Rezervacija je sačuvana, zaliha umanjena | 200 |
| `Rejected` | Inventory odbija zahtev sa razlogom | 409 |
| `Invalid` | Komanda ne prolazi validaciju | 400 |

Adapteri čuvaju podatke u memoriji. Zaštita konkurentnih zahteva važi u jednom procesu; trajno skladištenje i koordinacija više procesa zahtevaju odgovarajući adapter.

### Stil i podrazumevane vrednosti

C# datoteke prate `.editorconfig`: standardna uvlačenja, vitičaste zagrade i potpisi metoda/konstruktora u jednoj liniji. Koriste se obične `class` deklaracije (nema `record` niti `with` izraza), sa inicijalizovanim podrazumevanim vrednostima. Ostatak formatiranja prati uobičajeni Visual Studio C# stil.
U produkcionom kodu nema eksplicitnog `throw` niti `return null`. Objekti koji predstavljaju nedostajuće podatke imaju prazan `Guid` (`Guid.Empty`); operacije vraćaju rezultat sa stabilnim kodom greške.
Ugrađene .NET biblioteke i dalje mogu prijaviti infrastrukturne greške ili otkazivanje izuzetkom; taj okvirni mehanizam nije potpuno moguće eliminisati.

### Gde šta pripada

- `Domain/Inventory`, `Domain/Reservations`: poslovni modeli, pravila i domenom definisane greške.
- `Api/Dtos`: HTTP DTO tipovi sa sufiksom `Dto` (uključujući status servisa).
- `Application/Interfaces`: **samo interfejsi**; `Application/Inventory`, `Application/Reservations`: zahtevi, rezultati, implementacije use-case-ova i validatori; `Application/Results`: tehnički rezultat zaključavanja.
- `Infrastructure`: in-memory adapteri, zaključavanje i implementacije skladišta.
- `Api`, `ConsoleUi`: HTTP/terminal prezentacija i composition root.
- `Mcp/Interfaces`, `Mcp/Models`, `Guardrails/Interfaces`, `Guardrails/Models`: modeli i interfejsi **razvojnih alata**; namerno nisu prebačeni u poslovni `Domain`, da ne bi narušavali njegovu nezavisnost.
