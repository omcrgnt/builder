# builder — developer guide

Status: draft. Generated for org-wide developer automation; review before converting the PR.

## Purpose

Two-pass resource factory (Seed → Build) over `res.Registry`: the package converts configuration specs into real resources. DI is `sdi.Resolve`'s responsibility.

## Core types

| Entity | Role |
| --- | --- |
| `Builder` | config spec before materialization: `Build() (any, error)` |
| `NewResourceer` | wire type whose resource is created lazily at `Build` via deferred spec |
| `BuildConfiger` | registers a config spec at seed: `BuildConfig() (Builder, error)` |
| `Seed` | walks first-level exported fields of an appResources struct using reflection and registers build specs |
| `Build` | walks the registry; materializes every `Builder`, inherits spec tags, removes the config entry |
| `SeedMap` / `SeedMapFor` | map from `BuildConfiger` field name (and UPPER first segment of `ecfg` tag) to the corresponding config specs, cached by `Seed` |

## Usage

Declare the appResources struct: exported fields implement either `BuildConfiger` (config specs) or `NewResourceer` (wire types):

```go
type appResources struct {
	HTTP    HTTPConfig    `ecfg:"http"`   // BuildConfiger
	DB      DBConfig      `ecfg:"db"`     // BuildConfiger
	Tracer  TracerFactory            // NewResourceer
}
```

Seed registers the specs before env configuration:

```go
reg := res.New()
if err := builder.Seed(reg, &app); err != nil {
	return err
}
```

Load env values into the specs (doc.go's `ecfg.Apply` is outdated — the current API is `ecfg.LoadEnv`):

```go
if err := ecfg.LoadEnv(reg, &app); err != nil {
	return err
}
```

Build materializes every spec into a real resource:

```go
if err := builder.Build(reg); err != nil {
	return err
}
```

Note: `builder` is currently not called by other packages in the codebase — position it as a standalone utility.

## Rules

1. Declare exactly one interface per exported field of appResources: either `BuildConfiger` or `NewResourceer`.
2. Spec tags are inherited by the built resource when registering it (`res.TagReplaceable`, `res.TagFixed`, etc.).
3. On `Build` error the spec remains in the registry — fix and re-run `Build` or handle the error.
4. `SeedMap` keys are the field names plus the UPPER first segment of the `ecfg` tag for `BuildConfiger` fields.

## Integration

- Single dependency: `omcrgnt/res`.
- Pipeline per doc.go: `builder.Seed(reg, &appResources)` → env configuration → `builder.Build(reg)` → `sdi.Resolve`; note that `ecfg.Apply` in doc.go is outdated (the current API is `ecfg.LoadEnv`).
