# MaestroPesto

Local-first Flutter application for managing cooking recipes.

## Status

POC in progress:

- responsive desktop/mobile interface
- recipe binder with search and tags
- demonstration recipe cards
- Ciqual data retained in XML format

## Run

```powershell
flutter pub get
flutter run -d windows
```

## Test

```powershell
flutter test
```

## Structure

```text
lib/        Flutter application
test/       tests
ciqual/     Ciqual XML source
database/   target SQLite schema
scripts/    project scripts
```
