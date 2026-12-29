# OxVoidArena

FiveM OX server — **OX Core + ox_lib + ox_inventory + ox_target + ox_appearance** resources dala, run karanna ready widiyata hadala thiyenawa.

## Athule thiyena resources

| Resource | Version | Folder | Note |
|---|---|---|---|
| ox_lib | v3.43.2 | `resources/[ox]/ox_lib` | Overextended "ox" repo eken build karapuwa |
| cfxlua-require | v1.0.2 | `resources/[ox]/cfxlua-require` | ox_lib dependency (folder name eka `cfxlua-require`, resource name eka `require`) |
| ox_core | v1.5.14 | `resources/[ox]/ox_core` | Framework eka (character select, accounts, groups...) |
| ox_inventory | v2.48.3 | `resources/[ox]/ox_inventory` | Inventory system |
| ox_target | v1.18.1 | `resources/[ox]/ox_target` | Eye target |
| ox_appearance | v1.0.1 | `resources/[ox]/ox_appearance` | Clothing shops + outfits (Lua only) |
| oxmysql | v2.15.0 | `resources/[ox]/oxmysql` | OX walata ona MySQL dependency — nathuwa server start wenne na |
| fivem-appearance | v1.3.1 | `resources/[standalone]/fivem-appearance` | ox_appearance eke UI eka (clothing menu) |

> **ox_appearance note:** Overextended eke official `ox_appearance` GitHub repo eka dan 404 (removed). Ethakota version eka mirror ekakin verified copy ekak damma (fxmanifest eke author/repository fields original ewa). Anith serama official release versions walin source build karapuwa — web UIs sahithawa build karala thiyenawa.

## Server eka run karana widiya

### 1. FXServer (FiveM server binary) ganna

- Windows: https://runtime.fivem.net/artifacts/fivem/build_proot_windows/master/ — latest `server.7z` download karala extract karanna
- Linux: https://runtime.fivem.net/artifacts/fivem/build_proot_linux/master/ — latest `fx.tar.xz` download karala extract karanna

### 2. MySQL / MariaDB install karanna

- Windows: XAMPP install karala MySQL start karanna
- Linux: `sudo apt install mariadb-server` wage

### 3. Database eka hadaganna

`database.sql` import karanna (phpMyAdmin → Import, nathnam terminal eken):

```bash
mysql -u root -p < database.sql
```

Meeka `oxvoidarena` kiyala database ekak hadala, OX Core tables (users, characters, accounts, ox_inventory...) serama danawa.

### 4. server.cfg edit karanna

`server.cfg` file eke me deka **sure ekata** change karanna:

```cfg
sv_licenseKey "................"          <- https://keymaster.fivem.net eken
set mysql_connection_string "mysql://root:YOUR_PASSWORD@127.0.0.1/oxvoidarena?charset=utf8mb4"
```

Admin kenekwa hadanna (optional) — oyage FiveM id eka (F8 console eke `players` gahaddi penawa):

```cfg
add_principal identifier.fivem:YOUR_FIVEM_ID group.admin
```

### 5. Files copy karanna

FXServer extract karapu thana `server-data` folder ekak enawa. Eka athulata:

- me repo eke `resources/` folder eka copy karanna
- me repo eke `server.cfg` file eka copy karanna

### 6. Server eka start karanna

Windows (FXServer.exe thiyena folder eke):

```bat
FXServer.exe +exec server.cfg
```

Linux:

```bash
./FXServer +exec server.cfg
```

Port: **30120** (TCP + UDP) — router eken forward karanna. Local test nam FiveM F8 console eke:

```
connect 127.0.0.1:30120
```

### 7. Game eke check karanna

- Character select screen eka enawa → character ekak create karanna
- **Inventory:** game Settings → Keybinds wala inventory key eka balanna (default F2)
- **Target:** item/object ekak dakiddi target key (default right Alt) obala balanna
- **Clothing shop:** los santos clothing stores wala marker ekata yanna → ox_appearance menu eka open karanna

## Folder structure

```
OxVoidArena/
├── server.cfg                      <- config (license key + mysql + ensures)
├── database.sql                    <- import karanna ona DB file eka
└── resources/
    ├── [ox]/
    │   ├── ox_lib/  cfxlua-require/  ox_core/  ox_inventory/
    │   ├── ox_target/  ox_appearance/  oxmysql/
    └── [standalone]/
        └── fivem-appearance/
```

## Troubleshooting

| Error | Reason / fix |
|---|---|
| `Unable to load UI` (ox_lib) | ox_lib web build eka na. Me repo eke build karala thiyenawa — `resources/[ox]/ox_lib/dist/web/` thiyenawa kiyala check karanna |
| Server start wela inventory open wenne na | `inventory:framework` convar eka "ox" da balanna (server.cfg eke setr karala thiyenawa), ox_inventory ox_core ta passe start wenawada balanna |
| Database connect error | `mysql_connection_string` password/user/db name match wenawada balanna; MySQL server eka on da balanna |
| `OneSync` error | `set onesync infinity` server.cfg eke thiyenna ona (already thiyenawa), anith `set onesync` lines nathda balanna |
| Clothing menu blank | `fivem-appearance` resource eka start wenawada console eke balanna (`ensure ox_appearance` ta kalin start wenna ona) |

## Versions / credits

Overextended projects (LGPL-3.0 / GPL licences athule): [ox_lib](https://github.com/overextended/ox_lib), [ox_core](https://github.com/overextended/ox_core), [ox_inventory](https://github.com/overextended/ox_inventory), [ox_target](https://github.com/overextended/ox_target), [oxmysql](https://github.com/overextended/oxmysql) · [fivem-appearance](https://github.com/pedr0fontoura/fivem-appearance) by pedr0fontoura.
