# Politicians in any country

Today the politicians tables only know the UK. A politician's house must be
one of the UK's chambers, their country one of the UK's four nations, and
their official ID a whole number. Germany and Sweden don't fit:

- the Bundestag, 16 Landtage and the European Parliament are houses no
  CHECK allows;
- a German member's region is a Land;
- many German members sit for a list, not a constituency;
- the Riksdag's IDs are text with a leading zero ("0592345073323").

This plan lets the same tables hold every country's politicians. Each
instance only shows its own. A spike put Bundestag, Berlin and Riksdag
members through the import with the CHECKs widened by hand. This is the
structure that replaces that.

## What changes

### Houses: a table, not a CHECK

`houses` has one row per chamber whose members we keep, as the politicians
list's tabs name it: the Commons, the Lords, the Bundestag, the
Abgeordnetenhaus of Berlin, the Riksdag, the European Parliament. Its
columns:

- `slug`, the key;
- `country`, the instance it belongs to (`uk`, `de`, `se`), or null for a
  house several countries share.

`politicians.house` becomes a foreign key to it, in place of
`politicians_house_check`.

Every instance's database holds every country's houses, since migrations
are the same everywhere. An instance shows its own country's houses, plus
any shared house its manifest turns on: Germany turns on the European
Parliament. A new house is a row in a migration and its entry in the
country's module, as a new house is today. A test fails if a module names
a house with no row, or a row has no module.

| slug | country |
| --- | --- |
| `commons` | `uk` |
| `lords` | `uk` |
| `scottish-parliament` | `uk` |
| `bundestag` | `de` |
| `landtag-be` | `de` |
| `riksdag` | `se` |
| `european-parliament` | null |
| `other` | null |

`other` stays as it is: notable people we keep who sit in no house we
import.

### Regions: optional, named per country

`politicians.country` becomes `politicians.region`, a foreign key to
`regions`. Each row of `regions` is a part of a country that politicians
are grouped by: a nation of the UK, a Land of Germany. Sweden has none.
The valkrets is already the smallest area, so Riksdag members have no
region.

| slug | country |
| --- | --- |
| `england` | `uk` |
| `scotland` | `uk` |
| `bayern` | `de` |
| `berlin` | `de` |

A member's region is set by their import:

- an MP's comes from their constituency, as now;
- a Bundestag list member's comes from their Land list;
- a Landtag member's is the Land their Landtag belongs to.

A house has no region of its own, so a filter for Bayern finds both the
Bundestag members from Bayern and the Bayern Landtag's members.

### Seats

`politicians.seat` says how a member holds their seat. It's a CHECK, since
the kinds are the same in every country:

- `constituency`: elected for an area they hold. MPs, constituency MSPs,
  German direct winners, and Riksdag members for their valkrets.
- `list`: elected from a party list. Regional MSPs, and German list and
  moved-up members.
- `substitute`: sitting in for someone who's away, such as a Swedish
  minister's ersättare.
- `appointed`: not elected. Peers.

`constituency` keeps its meaning: the area they hold, or null. A German
list member's constituency is null, even though abgeordnetenwatch names
the one they stood in. Their region says where they're from.

### Official IDs: text, named by their source

`politicians.official_id` becomes text, written as the source and the ID:
`parliament:172`, `scottish-parliament:5612`, `abgeordnetenwatch:180423`,
`riksdagen:0592345073323`. The unique index is then a plain one, in place
of the `CASE` that folds the Commons and the Lords together. The Commons
and the Lords already share Parliament's IDs. A German member who moves
from a Landtag to the Bundestag keeps abgeordnetenwatch's ID, and stays
the same politician with a new house.

The same migration:

- rewrites the IDs inside held imports' stored results (`import_runs.result`),
  so a held import applied afterwards still matches;
- comes with generated row types for the politician queries, since the
  spike found four places the hand-written types hid the change. Two were
  in UK imports.

### Contacts (only if Germany moves its tracking here)

`contacts` has one row per time we spoke with or briefed a politician
outside email: a call, a meeting, a briefing, a visit. Its columns:

- `notable_person_id`;
- `way`: `call`, `meeting`, `briefing` or `visit`;
- `on`, the date;
- `by`, the staff member;
- `note`;
- `ask_id`, if it put an ask to them.

| notable person | way | on | by | note |
| --- | --- | --- | --- | --- |
| Max Mustermann | `call` | 2026-11-12 | jane.smith@example.com | Interested, wants the briefing paper |
| Max Mustermann | `briefing` | 2026-11-26 | jane.smith@example.com | 30 minutes in his Berlin office |

Free-text notes (`notes`) stay for everything else. Whether this table is
needed, and what its ways are, waits on what Germany's policy team records
today. Until then it isn't built.

## What isn't stored

- **Houses' and regions' names.** They're copy, per locale, in each
  country's module: "Bundestag", "Abgeordnetenhaus Berlin", "Bayern".
- **Which houses an instance shows.** That's its country, plus its
  manifest's shared houses.
- **A supporter's representatives.** They're worked out each time from
  the address: its areas, then the members who hold them, ordered by the
  country's rule.
- **Salutations' rules and letter greetings.** Those are code in each
  country's module. The salutation itself stays a column, as now.

## What a person sees

- **The politicians list's tabs and filters come from the instance's own
  houses and regions.** A UK instance looks as it does today. A German one
  has tabs for the Bundestag, each Landtag and the European Parliament,
  and a Land filter. A Swedish one has one tab and no region filter.
- **A politician's page says how they sit:** "List member for Bayern",
  "MP for Hamburg-Wandsbek", "Substitute".
- **Nothing changes for UK staff,** apart from the seat appearing on
  politicians' pages.

## Data protection

This adds no new data about supporters. Seats and regions are public facts
about politicians in their public role. Contacts would be staff's records
of their dealings with politicians, as letters and one-off emails already
are ("A full history of everyone", `docs/domain-concepts.md`), and follow
the same rules.

Each country's instance has its own database and its own controller.
Germany's instance needs its own record of processing and privacy policy,
rather than the UK's `docs/data-protection.md`.

## Open questions

- **Each UK house's seat values, for the backfill.** MSPs are constituency
  or list today (`scottish-parliament.ts` reads both). How does the
  Senedd's closed-list system from 2026 map? And MLAs, elected by STV in
  multi-member constituencies?
- **Prefixed IDs or a source column.** Prefixing keeps one plain unique
  index and needs no lookup. A `source` column would be easier to query,
  but repeats what the house already implies.
- **Every country's houses in every database.** It's harmless, and keeps
  the migrations identical everywhere. The alternative is a table each
  instance fills from its own module, which would drift from the code.
