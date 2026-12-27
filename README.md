# Asgard Gym

A Windows desktop application for gym member management: members, services and visits.

## Features
- Member registration and records (Korisnik)
- Services and member-service assignments (Usluga, UslugaKorisnika)
- Visit tracking (Posjeta)
- Login window and add/edit dialogs

## Tech stack
- WPF (C# / XAML)
- Entity Framework Core with SQLite

## How to run
Open `AsgardGym.sln` in Visual Studio and run the `AsgardGym` project (Windows required). The local SQLite database is created from EF Core migrations and is not committed to this repository; background/logo images are likewise not committed.
