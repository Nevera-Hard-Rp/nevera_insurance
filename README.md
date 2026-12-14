<div align="center">

<img src="https://i.ibb.co/QvFHWktQ/Nevera-Insuirance.jpg" alt="Nevera Court — FiveM DOJ / Court System" width="100%">

# NEVERA Insurance

Insurance offices, policies and claims for FiveM. By FeniX - NEVERA DEVELOPMENT.

> **Status: 1.0.0 in development.** This build is the foundation: configuration, five languages,
> offices (blips, desk clerks, targets), framework bridge and database. A player can walk to a
> desk and see which insurances it offers. **Buying policies, claims, the tablet interface,
> agent work and the links to other scripts are not part of this build.** Options for those
> are already in `config.lua` and are marked *(later)* below.

## Requirements

| What | Needed |
|---|---|
| [ox_lib](https://github.com/overextended/ox_lib) | yes |
| [oxmysql](https://github.com/overextended/oxmysql) | yes |
| OneSync | yes (the server checks player positions) |
| MariaDB 10.4 or newer | yes (MySQL is not tested) |
| QBCore, Qbox or ESX | no, `standalone` works without |
| ox_target or qb-target | no, a key prompt is used without |

## Installation

1. Put the folder `nevera_insurance` into your `resources`.
2. Add it to `server.cfg` after its dependencies:

   ```cfg
   ensure oxmysql
   ensure ox_lib
   ensure qb-core            # or qbx_core / es_extended / nothing
   ensure ox_target          # or qb-target, optional
   ensure nevera_insurance

   add_ace group.admin nevera_insurance.admin allow
   ```

3. The database tables are created at the first start (`sql/001_init.sql`). Importing that file
   by hand is also safe.
4. In `config.lua`, set the coordinates of the offices you want and change `enabled = false` to
   `enabled = true`. The shipped coordinates are placeholders.
5. Add the job (for insurance agents):
   - **QBCore:** copy the entry from `install/jobs_qb.lua` into `qb-core/shared/jobs.lua`.
   - **Qbox:** add the same job to `qbx_core/shared/jobs.lua`, using that file's format.
   - **ESX:** add a job named `insurance` with grades 0, 1 and 2 (`jobs` and `job_grades`).
   - **standalone:** return the job from `Editable.GetJob` in `editable/server.lua`.

## Frameworks

`Config.Framework = 'auto'` picks the running framework in this order: Qbox, QBCore, ESX, and
falls back to `standalone` when none runs. You can also name one. If the named framework is not
running, the resource refuses every request and says so in the server console.

| Value | Identity | Money and job | Vehicle owner |
|---|---|---|---|
| `qb` | citizenid | qb-core | `player_vehicles` |
| `qbx` | citizenid | qbx_core | `player_vehicles` |
| `esx` | identifier | es_extended | `owned_vehicles` |
| `standalone` | license (or yours) | your functions | your functions |

The Qbox and ESX adapters have not been tested on a live Qbox or ESX server yet.

In `standalone`, money, jobs and vehicle ownership are **refused** until you fill in the
functions in `editable/server.lua`.

## Offices

| id | Sells | Suggested place |
|---|---|---|
| `health_life` | health, life | hospital |
| `vehicles` | vehicle liability, comprehensive | city |
| `marina` | boats | marina |
| `property` | property | real-estate agency |
| `airport` | aircraft | LS International Airport |
| `business` | business property, liability | business district |
| `cargo` | cargo | port |

An office is active only when it is enabled **and** sells at least one enabled product. An
inactive office has no blip, ped or target zone and is not answered by the server. Peds, desk
objects and target zones exist only while a player is within `Config.General.spawnDistance`.

## Configuration

Everything below is in `config.lua`.

### General, framework, inventory, target

| Option | Meaning |
|---|---|
| `Config.General.locale` | `en`, `hr`, `de`, `es`, `fr` |
| `Config.General.debug` | extra console output |
| `Config.General.currency` | `symbol`, `position` (`before`/`after`), `space`, `thousands` *(later)* |
| `Config.General.accounts` | accounts money may move on: `bank`, `cash` |
| `Config.General.defaultAccount` | preselected account *(later)* |
| `Config.General.policyNumberFormat` | `{YY}`, `{MM}`, `{SEQ}` *(later)* |
| `Config.General.spawnDistance` | distance at which desks appear |
| `Config.Framework` | `auto`, `qb`, `qbx`, `esx`, `standalone` |
| `Config.Inventory` | `auto`, `ox`, `qb`, `ps`, `qs`, `none`. Only reported in the status for now |
| `Config.Target` | `auto`, `ox_target`, `qb-target`, `textui` |

### `Config.Offices` (one entry per office)

| Field | Meaning |
|---|---|
| `id` | unique name, at most 32 characters |
| `enabled` | on/off switch |
| `label` | locale key of the office name |
| `coords` | `vec4(x, y, z, heading)` of the desk |
| `radius` | how close a player must be |
| `ped` | `{ model = '...' }` or `false` for a target zone without a clerk |
| `prop` | optional desk object `{ model = '...', coords = vec4(...) }` |
| `blip` | `{ sprite, color, scale, name }` or `false`; `name` is optional |
| `hours` | `false` or `{ from = 8, to = 20 }`, server time; `22` to `6` wraps past midnight |
| `jobs` | jobs whose employees serve here *(later)* |
| `duty` | duty point *(later)* |
| `replacementSpawn` | where the courtesy car appears *(later)* |
| `products` | keys from `Config.Products` |

### `Config.Products`

Types: `vehicle`, `kasko`, `boat`, `aircraft`, `property`, `business`, `cargo`, `liability`,
`health`, `life`. Each has its own `enabled` switch, so you can leave a type to another script.

| Field | Meaning |
|---|---|
| `enabled` | on/off switch |
| `label`, `description`, `icon` | locale keys and Font Awesome icon of the menu entry |
| `packages`, `durations` | offered packages and terms in days *(later)* |
| `coverage` | risks covered by each package, names are `risk_<name>` locale keys *(later)* |
| `mandatory` | insurance that is required by law in the game *(later)* |
| `appliesTo`, `requiresLiability` | comprehensive: where it applies and whether liability is needed first *(later)* |
| `kinds` | liability: `personal`, `professional` *(later)* |

### `Config.Pricing` *(later)*

| Option | Meaning |
|---|---|
| `rulesVersion` | stored on every policy; raise it when prices or coverage change |
| `durations` | price multiplier per term |
| `packages` | price multiplier per package |
| `deductible` | share of a loss the player pays, per package |
| `payoutCap` | highest payout as a share of the insured value, per package |
| `vehicle.base`, `vehicle.class` | liability price and multiplier per GTA vehicle class |
| `kasko.maxAgeMonths` | oldest vehicle, boat or aircraft that can get comprehensive cover |
| `kasko.requireFirstRegistration` | refuse when the first registration date is unknown |
| `kasko.rateByAge` | age bands: `maxMonths` and `rate` (share of the value) |
| `property.rate` | share of the property value |
| `business.rate`, `business.type` | share of the purchase price and multiplier per business type |
| `cargo.rate`, `cargo.perDay` | share of the cargo value, or a price per day |
| `liability.personal`, `liability.professional` | prices; `professional.job` lists who can buy |
| `health.base`, `health.discount` | price and share of a hospital bill covered per package |
| `life.base`, `life.payoutMax` | price and highest payout |
| `maxPayout` | highest payout for covers without an insured value; `0` = not paid |
| `newPlayer` | cheaper health cover: `enabled`, `maxPlaytimeHours`, `healthDiscount` |
| `bonusMalus` | `perClaimFreeYear`, `maxDiscount`, `perClaim`, `maxSurcharge` |
| `fees` | `duplicateCard`, `autoRenew`, `cancel`, `latePayment` |
| `cancelRefund` | share of the unused days refunded on cancel |

### Renewal, claims, extras *(later)*

| Option | Meaning |
|---|---|
| `Config.Renewal` | `autoRenew`, `reminderDays`, `gracePeriodDays` |
| `Config.Claims.approval` | `agent`, `auto` or `admin` |
| `Config.Claims.waitingPeriodDays` | a policy must be this old on the day of the loss |
| `Config.Claims.cooldownDays` | between paid claims on one policy |
| `Config.Claims.oneOpenPerSubject` | one open claim per insured object |
| `Config.Claims.policeReportAbove`, `policeReportRisks` | when a police report is required |
| `Config.Claims.secondApprovalAbove` | when a second person must confirm |
| `Config.Roadside.enabled` | free towing with comprehensive cover |
| `Config.ReplacementVehicle` | `enabled`, `packages`, `days`, `models` by vehicle class |

### Jobs and police *(later)*

| Option | Meaning |
|---|---|
| `Config.Jobs.name` | the insurance job |
| `Config.Jobs.paySalaries` | `false` when your framework already pays salaries |
| `Config.Jobs.grades[x]` | `pay`, `sell`, `review`, `secondApproval`, `setPrices` |
| `Config.Jobs.commission`, `claimBonus` | what an agent earns per sale and per processed claim |
| `Config.Jobs.societyShare`, `society` | share of premiums for the company account |
| `Config.Jobs.stash` | employee storage: `enabled`, `slots`, `weight` |
| `Config.Jobs.npcSellsWhenNoAgent`, `callTimeoutSeconds` | when the desk NPC sells |
| `Config.BossPriceRange` | how far the manager may move prices: `min`, `max` |
| `Config.Police` | `jobs` that may check policies, `requireDuty`, `noInsuranceFine` |

### Integrations

Each link has `enabled` plus the resource name (`resource` or `resources`) and, where needed,
`export`. A link without an adapter does nothing yet.

`documents`, `housing`, `business`, `robbery`, `hospital`, `garages`, `cargo`, `vehiclekeys`,
`dispatch`, `fines` *(later)*, and `menuguard` (works now: only one menu open at a time, with
`nevera_menuguard`).

### Commands, keys, notifications, UI, logs

| Option | Meaning |
|---|---|
| `Config.Commands.<key>` | `enabled`, `name`, `who` (`everyone`, `police`, `admin`) |
| `Config.Keys.interact` | `control` and `label` for the key prompt |
| `Config.Notify.system` | `auto` (ox_lib), `ox`, `qb`, `esx`, `custom` |
| `Config.UI` | `accent`, `accentPresets`, `scale`, `playerLanguageChoice` *(later)* |
| `Config.Logs` | `webhookConvar`, `events` *(later)* |
| `Config.ExportAllowlist` | resources that may call exports that change data *(later)* |

## Commands

| Command | Who | What |
|---|---|---|
| `/insurancestatus` (also in the server console) | ACE `nevera_insurance.admin` | prints framework, database, products, offices and integrations to the server console |

The other commands in `Config.Commands` (`myinsurances`, `checkinsurance`, `closeinsurance`)
are reserved and not registered in this version.

## Price formulas *(used from the buying step on)*

Prices are calculated by the server, per 30 days, from the numbers in `config.lua`.

| What | Formula |
|---|---|
| Longer term | 30-day price × `durations[days]` |
| Vehicle, boat, aircraft liability | `vehicle.base` × `vehicle.class[class]` × package |
| Comprehensive | vehicle value × age band rate × package |
| Property | property value × `property.rate` × package |
| Business property | purchase price × `business.rate` × `business.type[type]` × package |
| Cargo | average cargo value × `cargo.rate` × package (`perDay`: a price per day) |
| Liability | `personal`, or `professional.base` × `professional.job[job]`, × package |
| Health | `health.base` × package, less the new-player discount |
| Life | `life.base` × package |
| Claim payout | loss × (1 − deductible), at most insured value × `payoutCap` |
| Cancel refund | premium × unused share of the term × `cancelRefund` |

## Hooks (`editable/`)

These files stay open. Every function has a safe default. If a function that runs **before**
an action raises an error, the action is refused.

| Function | Side | Default | Called |
|---|---|---|---|
| `Editable.CanBuyPolicy(src, product, ref)` | server | `true` | before a purchase *(later)* |
| `Editable.OnPolicyPurchased(src, policy)` | server | nothing | after a purchase *(later)* |
| `Editable.OnPolicyExpired(policy)` | server | nothing | when a policy expires *(later)* |
| `Editable.OnClaimFiled(src, claim)` | server | nothing | after a claim is filed *(later)* |
| `Editable.OnClaimPaid(src, claim, amount)` | server | nothing | after a payout *(later)* |
| `Editable.GetVehicleValue(plate, model)` | server | `nil` | to price comprehensive cover *(later)* |
| `Editable.GetCargoValue(src, deliveryId)` | server | `nil` | to price and pay cargo cover *(later)* |
| `Editable.GetBusinessValue(id)` | server | `nil` | to price business cover *(later)* |
| `Editable.GetPropertyValue(id)` | server | `nil` | to price property cover *(later)* |
| `Editable.GetVehicleAge(plate)` | server | `nil` (no comprehensive) | age in months *(later)* |
| `Editable.GetIdentifier(src)` | server | license | standalone |
| `Editable.GetName(src)` | server | player name | standalone |
| `Editable.GetJob(src)` | server | `unemployed` | standalone |
| `Editable.GetMoney(src, account)` | server | `0` | standalone |
| `Editable.RemoveMoney(src, account, amount, reason)` | server | `false` | standalone |
| `Editable.AddMoney(src, account, amount, reason)` | server | `false` | standalone |
| `Editable.GetVehicleOwner(plate)` | server | `nil` | standalone |
| `Editable.GetVehicleModel(plate)` | server | `nil` | standalone |
| `Editable.Notify(message, kind)` | client | ox_lib | when `Config.Notify.system = 'custom'` |
| `Editable.CanOpenOffice(officeId)` | client | `true` | before the desk menu opens |

Example, blocking the desk while the player is dead:

```lua
function Editable.CanOpenOffice(officeId)
    return not IsEntityDead(PlayerPedId())
end
```

## Events, callbacks and exports

`<resource>` is the folder name, normally `nevera_insurance`.

| Name | Type | When | Parameters |
|---|---|---|---|
| `<resource>:office:open` | ox_lib callback, client to server | a player uses a desk | `officeId`. Answer: `{ ok = true, products = {...} }` or `{ ok = false, err = code, from, to }` |
| `<resource>:client:notify` | net event, server to client | answer to the status command | locale key, type |

The server also listens to `playerDropped`; the client to `QBCore:Client:OnPlayerUnload`,
`esx:onPlayerLogout` and `onResourceStop`.

**Exports:** none in this version.

## Adding an adapter for another script

Each third-party script gets one small file in `bridge/<type>/<script>.lua` and a line in
`fxmanifest.lua`. `bridge/housing/_template.lua` shows the shape for a housing script. Adapters
only read data or call exports; they never write into another script's tables. Without an
adapter that function stays off and everything else works.

## Database

Tables start with `nevera_insurance_`: `policies`, `policy_history`, `claims`, `claim_history`,
`operations`, `bonus`, `prices`, `audit`. Applied migrations are recorded in
`nevera_migrations`. The database itself allows only one active policy per product and object
and one open claim per policy.

## Languages

`locales/en.lua` is the base. All five files have the same keys; a missing key falls back to
English. To add a language, copy `en.lua`, change the table name, add the file to
`shared_scripts` and set `Config.General.locale`.

## Security

- The client only says which desk it is at. The server checks identity, distance, opening
  hours and products, and limits how often a player may ask.
- Admin rights come from ACE (`nevera_insurance.admin`), never from a job name.
- Money calls accept only whole positive amounts on configured accounts.
- If the framework or the database is not ready, requests are refused.
- Secrets such as webhooks belong in a convar set with `set`, never `setr`.

## Performance

| State | resmon |
|---|---|
| idle | measure in game (resmon) |
| at a desk | measure in game (resmon) |

There are no permanent loops. Desks are created and removed with `lib.points`. Only the key
prompt fallback checks the key every frame, and only while a player stands at a desk.

## Version check

At start the resource makes one request to the `version_url` in `fxmanifest.lua` and prints
whether a newer version exists. Nothing about your server is sent. Turn it off with:

```cfg
set nevera_insurance_versioncheck 0
```

## Files that stay open under escrow

`config.lua`, `locales/`, `editable/`, `bridge/`, `sql/`, `install/`, `README.md`,
`CHANGELOG.md`, `version.json`.

## Support

Discord: https://discord.gg/MUw2uR5MZ6
Documentation: https://nevera-hard-rp.com/Nevera-Docs

