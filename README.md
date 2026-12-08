# notes-App

Jednostavna aplikacija za bilješke: React Native (Expo) za web + Supabase (anonimna prijava, RLS).

## Pokretanje

1. Instaliraj pakete i uskladi verzije s Expo SDK-om:
   ```
   npm install
   npx expo install --fix
   ```
2. Kopiraj `.env.example` u `.env` i upiši svoj Project URL i Publishable key iz Supabasea
   (Connect → Framework ili Settings → API Keys). Nikada ne stavljaj secret/service_role ključ.
3. U Supabase SQL Editoru pokreni `supabase/notes.sql` (jednom).
4. U Supabaseu uključi Authentication → Sign In / Providers → Anonymous → Allow anonymous sign-ins.
5. Pokreni:
   ```
   npx expo start --web --clear
   ```
   Aplikacija se otvara na http://localhost:8081.

## Struktura

| Putanja | Namjena |
| --- | --- |
| `src/app/index.tsx` | Početni zaslon |
| `src/app/_layout.tsx` | Raspored Expo Routera |
| `lib/supabase.ts` | Supabase klijent |
| `supabase/notes.sql` | Tablica i RLS pravilo |
| `.env.example` | Predložak postavki (stvarni `.env` se ne uploada) |
