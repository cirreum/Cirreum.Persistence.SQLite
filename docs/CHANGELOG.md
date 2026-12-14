# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.50] - 2026-12-14

### Fixed

- The package no longer requires the ASP.NET Core shared framework. It declared a reference to
  `Microsoft.AspNetCore.App` and used nothing from it, which made every application that
  referenced it depend on the ASP.NET Core runtime. It is built on
  `Cirreum.Persistence.Sql` 1.0.15, which carries the same fix.

### Updated

- Updated NuGet packages (.NET 10.0.16 security servicing wave).

## [1.0.49] - 2026-11-29

### Updated

- Updated NuGet packages (.NET 10.0.15 servicing wave).

## [1.0.48] - 2026-10-26

### Updated

- **`Cirreum.Domain`** — `5.1.0` → `5.1.1` (re-pinned against `Cirreum.Contracts` 6.2.0, host invocations). Where referenced, **`Cirreum.Messaging.Distributed`** — `2.0.6` → `2.1.0` (envelope `Subject`).

## [1.0.47] - 2026-10-25

### Updated

- Updated NuGet packages.

## [1.0.46] - 2026-08-29

### Updated

- Updated NuGet packages.

## [1.0.45] - 2026-08-25

### Updated

- Updated NuGet packages.

## [1.0.44] - 2026-08-24

### Updated

- Updated NuGet packages.

## [1.0.43] - 2026-08-20

### Updated

- Updated NuGet packages.

## [1.0.42] - 2026-08-19

### Updated

- Updated NuGet packages.

## [1.0.41] - 2026-08-17

### Updated

- Updated NuGet packages.

## [1.0.40] - 2026-08-04

### Updated

- Updated NuGet packages (Cirreum spine 4.2.0 wave: `Cirreum.Contracts` 4.2.0 / `Cirreum.Domain` 4.2.0 and current patch releases).

## [1.0.39] - 2026-07-31

### Updated

- Updated NuGet packages (Cirreum spine 4.0.1 wave: `Cirreum.Contracts` 4.0.1 / `Cirreum.Domain` 4.0.1 / `Cirreum.Kernel` 2.0.1 / `Cirreum.AuthenticationProvider` 2.0.3).

## [1.0.38] - 2026-07-30

### Updated

- Re-pinned `Cirreum.Domain` `2.0.0` → `3.0.0` — restores operation-authorization enforcement
  (the fail-open intercept fix shipped in Domain 2.0.1/3.0.0) and adopts the `IPolicyAuthorizer`
  vocabulary; see Cirreum.Domain `MIGRATION-v3.md`.

## [1.0.37] - 2026-07-29

### Updated

- Updated NuGet packages.

## [1.0.36] - 2026-07-27

### Updated

- Updated NuGet packages.

## [1.0.35] - 2026-07-24

### Updated

- Updated NuGet packages.

## [1.0.34] - 2026-07-24

### Updated

- Updated NuGet packages.

## [1.0.33] - 2026-07-20

### Updated

- Updated NuGet packages.

## [1.0.32] - 2026-07-19

### Updated

- Updated NuGet packages.

## [1.0.29] - 2026-07-04

### Updated

- Updated NuGet packages.

## [1.0.28] - 2026-07-04

### Updated

- Updated NuGet packages.

## [1.0.27] - 2026-07-04

### Updated

- Updated NuGet packages.

## [1.0.26] - 2026-05-10

### Updated

- Updated NuGet packages.

## [1.0.25] - 2026-05-07

### Updated

- Updated NuGet packages.

## [1.0.24] - 2026-05-01

### Updated

- Updated NuGet packages.
