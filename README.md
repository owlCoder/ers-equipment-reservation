# Equipment Reservation — ERS vežbe 5–8

Rezervacija opreme kroz isti poslovni model, Console UI i HTTP API. Primer povezuje integraciju modula sa AI razvojnim alatima, MCP-om, guardrails proverama i evaluacijama.

| Vežba | Tema | Deo primera |
|---|---|---|
| 5 | Integracija modula i ugovori | `Application`, `Infrastructure`, `Api`, `ConsoleUi` |
| 6 | Kontrolisan razvoj uz AI | [Projektna pravila](<AGENTS.md>), [.kova/](<.kova/>), [evidencija odluka](<.ai/AI_USAGE.md>) |
| 7 | MCP | [Mcp](<src/Mcp/>) |
| 8 | Hooks, guardrails i evaluacije | [Guardrails](<src/Guardrails/>), [evals](<evals/README.md>) |

## Priprema i provera

Potreban je .NET 8 SDK. Otvoriti [EquipmentReservation.sln](<EquipmentReservation.sln>) u razvojnom okruženju ili izvršiti iz ovog direktorijuma:

```bash
dotnet restore EquipmentReservation.sln
dotnet build EquipmentReservation.sln --configuration Release --no-restore
dotnet test EquipmentReservation.sln --configuration Release --no-build
```

Testovi pokrivaju poslovna pravila, validaciju, idempotentnost, konkurentne zahteve, granice arhitekture i ponašanje razvojnih alata.

## Arhitektura

`Domain` sadrži entitete i poslovna pravila (rezervacije i inventar). `Application` sadrži komande, upite, rezultate use-case-ova, validatore i orkestraciju; direktorijum `Application/Interfaces` sadrži isključivo interfejse. API DTO tipovi su u `Api/Dtos`, kao detalji HTTP adaptera. `Application/Results` sadrži samo tehnički rezultat preuzimanja zaključavanja, jer `IAsyncDisposable` nije domenski koncept. `Infrastructure` implementira portove; `Api` i `ConsoleUi` mapiraju ulaz i sklapaju zavisnosti. `Mcp` i `Guardrails` služe razvoju i ne ulaze u poslovno jezgro.

`InventoryReservationService` proverava raspoloživu količinu. `CreateReservationHandler` orkestrira rezervaciju preko write porta `IInventoryModule`; čitanje koristi `IInventoryReadModel`. `RequestId` je idempotency key, a `IReservationRequestLock` štiti istovremene pozive za isti zahtev. Isti ključ sa različitim podacima vraća `RequestPayloadMismatch`; posle neuspešnog upisa u memorijski repozitorijum pokušava se kompenzacija zaliha. Ako kompenzacija ne uspe, vraća se `InventoryCompensationFailed` umesto tvrdnje da su zalihe oporavljene.

## Pokretanje aplikacije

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

## AI razvojni tok

Konfiguracija primera pripremljena je za Kova 1.28+ (`owlcoder.kova-local`) i VS Code 1.100+, sa lokalnim Ollama modelom `qwen3:4b` ili besplatnim hosted modelom preko OpenRouter-a. Audit hook koristi Node.js, a `get_git_diff` i Kova checkpoint-i zahtevaju git repozitorijum.

1. Instalirati Kova ekstenziju i izabrati provajdera:
   - **Ollama (preporučeno):** `ollama pull qwen3:4b`, zatim u Kova chatu uključiti Thinking. Besplatno, bez limita zahteva i bez interneta; potrebno je oko 4 GB slobodne memorije.
   - **OpenRouter (rezerva za slabije računare):** **Kova: Set Up AI Provider** → preset OpenRouter → API ključ → besplatan model sa sufiksom `:free` koji podržava tool calls (npr. `nvidia/nemotron-3.5-lightning:free`). Ključ ostaje u VS Code SecretStorage, ne u `settings.json`.

   Groq i slični besplatni planovi sa malim limitom tokena po minutu brzo vraćaju rate limit, jer agent za jedno pitanje šalje više zahteva sa projektnim pravilima, opisima alata i sadržajem datoteka.
2. Izgraditi solution u **Release** konfiguraciji. Kova pokreće guardrail i MCP server sa `--configuration Release --no-build`; bez Release build-a guardrail blokira **svaki** alat (`ERS guardrail: ... bin/Release/net8.0/Guardrails ... No such file or directory`), a MCP server ne startuje (`McpServerFailed`). Task **ERS: Release build** iz [.vscode/tasks.json](<.vscode/tasks.json>) se pokreće pri otvaranju foldera ako VS Code dozvoli automatske task-ove; inače ga pokrenuti sa **Tasks: Run Build Task** (Cmd/Ctrl+Shift+B).
3. Inicijalizovati git (`git init`, pa početni commit), ako folder nije preuzet kao repozitorijum.
4. Otvoriti ovaj direktorijum kao VS Code workspace. U **Kova: Open Chat** izabrati model, mod i skill; posle dodavanja skill-a pokrenuti **Developer: Reload Window**.
5. Koristiti `architecture-review` u režimu **Plan**, zatim `implement-approved-plan` i `review-pull-request` u režimu **Manual**. Primer upita: `Koristeći izabrani skill, proveri da li InMemoryInventoryModule poštuje SOLID i AGENTS.md.`
6. Pregledati izmene, pokrenuti testove i zabeležiti prihvaćene ili odbijene predloge u [.ai/AI_USAGE.md](<.ai/AI_USAGE.md>).

`AGENTS.md` daje zajednička projektna pravila; skill-ovi su u [.kova/skills/](<.kova/skills/>). Plan služi analizi, a Manual traži odobrenje za izmene i komande. Ollama je podrazumevani provajder; promena `kova.provider` usmerava upit i kontekst na izabrani endpoint.

Za OpenAI-compatible provajdere (OpenRouter, Groq) Kova ne prikazuje thinking, pa modeli koji razmišljaju troše izlazni budžet pre odgovora. Workspace podešavanje `kova.context.reservedOutputTokens: 4096` u [.vscode/settings.json](<.vscode/settings.json>) ostavlja dovoljno prostora da model posle razmišljanja pozove alat; sa 1024 tokena odgovor se prekida pre tool call-a.

Pre pregleda izmena pokrenuti `git add -N .`. `get_git_diff` izvršava `git diff`, koji ne prikazuje nove datoteke dok nisu prijavljene git-u; bez toga `review-pull-request` ne vidi novu klasu ili test.

### Rešavanje problema

| Simptom | Uzrok i rešenje |
|---|---|
| Svaki alat je blokiran: `ERS guardrail: ... No such file or directory` | Nema Release build-a. Pokrenuti **ERS: Release build** (Cmd/Ctrl+Shift+B). |
| `McpServerFailed` | Isti uzrok: MCP server se pokreće sa `--no-build`. |
| `Cannot convert argument to a ByteString ... greater than 255` | Umesto API ključa nalepljen je drugi tekst (sa slovima kao što je `č`). Ponovo pokrenuti **Kova: Set Provider API Key** i nalepiti samo ključ; OpenRouter ključ počinje sa `sk-or-v1-`. |
| Model se ne vidi u listi modela | Kova prikazuje samo prvih 200 modela koje provajder vrati, a OpenRouter ih ima više. U `settings.json` upisati `kova.openaiCompatible.model` i postaviti `kova.openaiCompatible.discoverModels` na `false`. |
| `HTTP 429` ili stalni rate limit | Limit besplatnog plana (OpenRouter `:free`: oko 20 zahteva u minutu i 50 dnevno). Sačekati, izabrati drugi `:free` model ili preći na Ollama. |
| Dugo stoji na „Writing…“ | Besplatni modeli čekaju u redu, a thinking se ne prikazuje. Odgovor obično stiže za 1–3 minuta; upit suziti priloženom datotekom (`@putanja`). |
| Odgovor se prekida pre poziva alata | Premali izlazni budžet; proveriti `kova.context.reservedOutputTokens` (4096). |
| `get_git_diff` vraća grešku „Not a git repository“ | Folder nije git repozitorijum: `git init`, pa početni commit. |

## MCP i guardrails

[.kova/mcp.json](<.kova/mcp.json>) povezuje stdio MCP server. Alati su `get_project_structure`, `get_git_diff` i `run_unit_tests`; resources `project://instructions` i `project://readme` namenjeni su klijentima koji ih podržavaju. Server ograničava putanje na projektni direktorijum i izvršava unapred definisane komande. Test alat pokreće proces i zahteva odgovarajuće odobrenje u Kova; nije dostupan u režimu Plan.

Ručno pokretanje servera: `dotnet run --project src/Mcp`.

`Guardrails` obrađuje JSON događaj sa stdin-a: kod `0` dozvoljava poziv, a `2` ga blokira. Neispravan ulaz, pristup secret datotekama i destruktivne komande se blokiraju. Povezivanje je u [.vscode/settings.json](<.vscode/settings.json>) i [.kova/hooks.json](<.kova/hooks.json>); [audit hook](<scripts/kova-audit.mjs>) beleži događaje, bez odobravanja poziva.

[Evaluacioni scenariji](<evals/README.md>) proveravaju ponašanje agenta. Ocenu donosi član tima; `AiWorkflowArtifactsTests` proverava strukturu artefakata. Obim studentskog projekta i kontrolne tačke određuju dokumenti predmeta.



## Stil i podrazumevane vrednosti

C# datoteke prate `.editorconfig`: standardna uvlačenja, vitičaste zagrade i potpisi metoda/konstruktora u jednoj liniji. Koriste se obične `class` deklaracije (nema `record` niti `with` izraza), sa inicijalizovanim podrazumevanim vrednostima. Ostatak formatiranja prati uobičajeni Visual Studio C# stil.
U produkcionom kodu nema eksplicitnog `throw` niti `return null`. Objekti koji predstavljaju nedostajuće podatke imaju prazan `Guid` (`Guid.Empty`); operacije vraćaju rezultat sa stabilnim kodom greške.
Ugrađene .NET biblioteke i dalje mogu prijaviti infrastrukturne greške ili otkazivanje izuzetkom; taj okvirni mehanizam nije potpuno moguće eliminisati.

## Gde šta pripada

- `Domain/Inventory`, `Domain/Reservations`: poslovni modeli, pravila i domenom definisane greške.
- `Api/Dtos`: HTTP DTO tipovi sa sufiksom `Dto` (uključujući status servisa).
- `Application/Interfaces`: **samo interfejsi**; `Application/Inventory`, `Application/Reservations`: zahtevi, rezultati, implementacije use-case-ova i validatori; `Application/Results`: tehnički rezultat zaključavanja.
- `Infrastructure`: in-memory adapteri, zaključavanje i implementacije skladišta.
- `Api`, `ConsoleUi`: HTTP/terminal prezentacija i composition root.
- `Mcp/Interfaces`, `Mcp/Models`, `Guardrails/Interfaces`, `Guardrails/Models`: modeli i interfejsi **razvojnih alata**; namerno nisu prebačeni u poslovni `Domain`, da ne bi narušavali njegovu nezavisnost.
