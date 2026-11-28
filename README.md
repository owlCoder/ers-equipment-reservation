# Equipment Reservation — ERS vežbe 5–8

Primer aplikacije za rezervaciju opreme (.NET 8, Clean Architecture) i kontrolisanog razvoja uz AI agenta. Isti poslovni model koriste Console UI i HTTP API, a razvoj prate projektna pravila, skill-ovi, MCP server, guardrails, hook-ovi i evaluacije. Agent je [Kova](https://github.com/owlCoder/kova), VS Code ekstenzija koja radi sa lokalnim modelom preko Ollama ili sa besplatnim modelom preko OpenRouter-a.

| Vežba | Tema | Deo primera |
|---|---|---|
| 5 | Integracija modula i ugovori | `Application`, `Infrastructure`, `Api`, `ConsoleUi` |
| 6 | Kontrolisan razvoj uz AI | [AGENTS.md](<AGENTS.md>), [.kova/skills](<.kova/skills/>), [.ai/AI_USAGE.md](<.ai/AI_USAGE.md>) |
| 7 | MCP | [src/Mcp](<src/Mcp/>), [.kova/mcp.json](<.kova/mcp.json>) |
| 8 | Hooks, guardrails i evaluacije | [src/Guardrails](<src/Guardrails/>), [.kova/hooks.json](<.kova/hooks.json>), [evals](<evals/README.md>) |

## Sadržaj

1. [Preduslovi](#1-preduslovi)
2. [Preuzimanje i build](#2-preuzimanje-i-build)
3. [Podešavanje modela](#3-podešavanje-modela)
4. [Rad sa Kova](#4-rad-sa-kova)
5. [Rešavanje problema](#5-rešavanje-problema)
6. [MCP, guardrails i evaluacije](#6-mcp-guardrails-i-evaluacije)
7. [Aplikacija](#7-aplikacija)

## 1. Preduslovi

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [VS Code](https://code.visualstudio.com/) 1.100 ili noviji
- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/), za audit hook
- Kova ekstenzija (`owlcoder.kova-local`): u VS Code-u **Extensions** → „Kova“, ili `.vsix` sa [Kova releases](https://github.com/owlCoder/kova/releases/latest) preko **Extensions: Install from VSIX…**

## 2. Preuzimanje i build

```bash
git clone https://github.com/owlCoder/ers-equipment-reservation.git
cd ers-equipment-reservation
dotnet build EquipmentReservation.sln --configuration Release
dotnet test EquipmentReservation.sln --configuration Release --no-build
```

Folder otvoriti u VS Code-u (**File → Open Folder…**) i potvrditi da je pouzdan (**Trust**).

> **Važno:** Kova pokreće guardrail i MCP server iz **Release** build-a, bez ponovnog prevođenja. Bez njega agent ne može da pozove nijedan alat. Pri otvaranju foldera task **ERS: Release build** pokreće build automatski ako VS Code dozvoli automatske task-ove; u suprotnom ga pokrenuti sa **Tasks: Run Build Task** (Cmd/Ctrl+Shift+B).

## 3. Podešavanje modela

Izabrati jednu od dve opcije.

| | Ollama | OpenRouter |
|---|---|---|
| Cena | besplatno | besplatni `:free` modeli |
| Nalog i API ključ | nisu potrebni | potrebni |
| Internet | samo za preuzimanje modela | stalno |
| Limit zahteva | nema | ima (dnevni i po minutu) |
| Gde ide kod | ostaje na računaru | šalje se provajderu |
| Kada izabrati | podrazumevano | kada je lokalni model prespor |

### 3.1 Ollama (preporučeno)

1. Instalirati [Ollama](https://ollama.com/download) i pokrenuti ga.
2. Preuzeti model (oko 2,5 GB):

   ```bash
   ollama pull qwen3:4b
   ```

3. U VS Code-u otvoriti **Kova: Open Chat** (Cmd/Ctrl+Alt+K) → **Setup** → **Ollama** → model `qwen3:4b`.
4. U chatu uključiti **Thinking**; bez toga model ne poziva alate pouzdano.

`qwen3:4b` radi na računaru sa 8 GB RAM-a. Sa 16 GB može `qwen3:8b`, koji preciznije poziva alate. Ako je odziv spor, u **Kova: Open Settings** smanjiti Ollama kontekst na 16384 tokena.

### 3.2 OpenRouter

1. Napraviti nalog na [openrouter.ai](https://openrouter.ai/).
2. U **Settings → Keys** napraviti ključ i kopirati ga. Ključ počinje sa `sk-or-v1-`.
3. U VS Code-u pokrenuti **Kova: Set Up AI Provider** → **OpenRouter** → nalepiti ključ.
4. Izabrati besplatan model sa sufiksom `:free` koji podržava pozive alata (tool calling), na primer `nvidia/nemotron-3.5-lightning:free`. Spisak: [openrouter.ai/models?max_price=0](https://openrouter.ai/models?max_price=0).

Ključ se čuva u VS Code SecretStorage, ne u `settings.json`. Ne deliti ga i ne lepiti u chat.

Ograničenja besplatnih modela:

- Postoje dnevni limit i limit po minutu ([trenutne vrednosti](https://openrouter.ai/docs/api-reference/limits)). Jedno pitanje agentu troši više zahteva, jer svaki poziv alata ide ka modelu.
- Besplatni zahtevi čekaju u redu, pa odgovor može da stigne tek za 1–3 minuta.
- Dostupnost se menja; ako model ne odgovara, izabrati drugi `:free` model.
- Kova u listi prikazuje samo prvih 200 modela. Ako se željeni model ne vidi, upisati ga u korisnički `settings.json`:

  ```json
  "kova.openaiCompatible.model": "<id-modela>:free",
  "kova.openaiCompatible.discoverModels": false
  ```

## 4. Rad sa Kova

Kova u svaki upit automatski učitava projektna pravila iz [AGENTS.md](<AGENTS.md>). Skill se bira u meniju **Skill** iznad polja za unos, a mod sa **Shift+Tab**.

| Mod | Šta agent sme |
|---|---|
| **Plan** | samo da čita |
| **Manual** (Ask before changes) | da čita; svaka izmena i komanda traži odobrenje |
| **Edit** | da menja datoteke; komande traže odobrenje |
| **Auto** | da menja datoteke i pokreće dozvoljene komande |

Tok jedne izmene:

| Korak | Skill | Mod | Primer upita |
|---|---|---|---|
| 1. Analiza | `architecture-review` | Plan | `Opiši uticaj zahteva „…“ na slojeve i predloži plan.` |
| 2. Implementacija | `implement-approved-plan` | Manual | `Implementiraj usvojeni plan.` |
| 3. Pregled | `review-pull-request` | Manual | `Pregledaj moje izmene prema AGENTS.md i pokreni testove.` |
| 4. Evidencija | — | — | Zapisati prihvaćene i odbijene predloge u [.ai/AI_USAGE.md](<.ai/AI_USAGE.md>). |

Saveti:

- Pitati konkretno i priložiti datoteku sa `@`, na primer `@src/Infrastructure/Inventory/InMemoryInventoryModule.cs`.
- Pre koraka 3 pokrenuti `git add -N .`, inače pregled ne vidi nove datoteke.
- Svaki predlog proveriti u kodu. Predlog koji krši `AGENTS.md` (na primer `throw`) se odbija i beleži.
- Posle promene modela ili podešavanja otvoriti novi razgovor (`/clear`).
- Posle dodavanja novog skill-a pokrenuti **Developer: Reload Window**.

## 5. Rešavanje problema

| Simptom | Rešenje |
|---|---|
| Svaki alat je blokiran: `ERS guardrail: ... No such file or directory` | Nema Release build-a: pokrenuti **ERS: Release build** (Cmd/Ctrl+Shift+B). |
| `McpServerFailed` | Isti uzrok kao iznad. |
| Ollama: `connection refused` ili prazna lista modela | Pokrenuti Ollama i `ollama pull qwen3:4b`. |
| Ollama model odgovara, ali ne poziva alate | Uključiti **Thinking**. |
| `Cannot convert argument to a ByteString ...` | Umesto ključa je nalepljen drugi tekst. Ponovo pokrenuti **Kova: Set Provider API Key** i nalepiti samo ključ. |
| `HTTP 401` | Pogrešan ili obrisan API ključ. |
| `HTTP 429` | Dostignut limit besplatnog plana: sačekati, promeniti `:free` model ili preći na Ollama. |
| Model se ne vidi u listi | Upisati ga ručno (videti [3.2](#32-openrouter)). |
| Dugo stoji na „Writing…“ | Besplatni model čeka u redu ili razmišlja; sačekati ili suziti upit. |
| Odgovor se prekida pre poziva alata | Proveriti da je `kova.context.reservedOutputTokens` 4096 ([.vscode/settings.json](<.vscode/settings.json>)). |
| `get_git_diff`: „Not a git repository“ | Projekat nije kloniran: `git init`, pa početni commit. |

## 6. MCP, guardrails i evaluacije

**MCP server** ([src/Mcp](<src/Mcp/>), povezan u [.kova/mcp.json](<.kova/mcp.json>)) izlaže alate `get_project_structure`, `get_git_diff` i `run_unit_tests` i resurse `project://instructions` i `project://readme`. Putanje su ograničene na projektni direktorijum, a komande su unapred definisane. `run_unit_tests` pokreće proces, pa traži odobrenje i nije dostupan u modu Plan. Ručno pokretanje: `dotnet run --project src/Mcp`.

**Guardrails** ([src/Guardrails](<src/Guardrails/>), povezan u [.vscode/settings.json](<.vscode/settings.json>)) čita JSON događaj sa stdin-a i vraća `0` (dozvoljeno) ili `2` (blokirano). Blokira neispravan ulaz, pristup datotekama sa tajnama (`.env`, `secrets.json`) i destruktivne komande.

**Audit hook** ([scripts/kova-audit.mjs](<scripts/kova-audit.mjs>), povezan u [.kova/hooks.json](<.kova/hooks.json>)) beleži pozive alata i ništa ne odobrava.

**Evaluacije** ([evals](<evals/README.md>)) su scenariji za ručnu ocenu ponašanja agenta. `AiWorkflowArtifactsTests` proverava njihovu strukturu.

## 7. Aplikacija

### Pokretanje

```bash
dotnet run --project src/ConsoleUi
dotnet run --project src/Api
```

API ispisuje URL u terminalu. Endpoint-i: `GET /`, `GET /health`, `GET /inventory/{equipmentId}` i `POST /reservations`.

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
| `Rejected` | Inventar odbija zahtev sa razlogom | 409 |
| `Invalid` | Komanda ne prolazi validaciju | 400 |

Podaci se čuvaju u memoriji. Zaštita konkurentnih zahteva važi u okviru jednog procesa.

### Arhitektura

| Projekat | Odgovornost |
|---|---|
| `Domain` | Entiteti i poslovna pravila (rezervacije, inventar); ne zavisi ni od jednog projekta. |
| `Application` | Use-case-ovi, validatori i portovi; `Application/Interfaces` sadrži samo interfejse. |
| `Infrastructure` | In-memory implementacije portova i zaključavanje; bez poslovnih odluka. |
| `Api`, `ConsoleUi` | Prezentacija i composition root; HTTP DTO tipovi su u `Api/Dtos`. |
| `Mcp`, `Guardrails` | Razvojni alati, odvojeni od poslovnog jezgra. |
| `Tests` | Poslovna pravila, validacija, idempotentnost, konkurentnost, granice arhitekture i razvojni alati. |

`InventoryReservationService` proverava raspoloživu količinu. `CreateReservationHandler` orkestrira rezervaciju preko porta `IInventoryModule`, a čitanje ide preko `IInventoryReadModel`. `RequestId` je idempotency key: isti ključ sa drugačijim podacima vraća `RequestPayloadMismatch`, a `IReservationRequestLock` štiti istovremene pozive. Ako upis rezervacije ne uspe, zaliha se vraća; ako ni to ne uspe, vraća se `InventoryCompensationFailed`.

### Pravila koda

- Bez `throw` i `return null` u produkcionom kodu: neuspeh je `Result` sa stabilnim kodom greške, a nepostojeći ID je `Guid.Empty`.
- Obične `class` deklaracije, bez `record` i `with`.
- Formatiranje prema [.editorconfig](<.editorconfig>); potpisi metoda i konstruktora u jednoj liniji.

Kompletna pravila su u [AGENTS.md](<AGENTS.md>).
