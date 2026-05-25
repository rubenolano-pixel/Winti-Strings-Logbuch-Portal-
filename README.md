# 🎾 Winti Strings – Tennis Besaitungs-Service Portal

Ein professionelles Kunden-Portal für den Tennis-Besaitungs-Service **Winti Strings** in Winterthur.

## Tech Stack

- **Frontend:** React 19 + Vite
- **Styling:** Tailwind CSS
- **Backend:** Supabase (Auth + PostgreSQL)

## Features

### Für Kunden
- 🔐 **Magic Link Login** – passwordlos per E-Mail
- ⏳ **Pending-Flow** – Registrierung mit Admin-Freischaltung
- 📊 **Dashboard** – aktuelle Bespannung, Verschleissbalken, Empfehlung & Stats
- 📋 **Logbuch** – Timeline aller Bespannungen mit Jahres-Filter

### Für Admin (ruben.olano@hotmail.com)
- 👥 **Kundenverwaltung** – alle Kunden einsehen, aktivieren/deaktivieren
- ✅ **Pending-Anfragen** – neue Kunden freischalten
- 🎾 **Bespannung erfassen** – Saite, Spannung, Typ, Bewertung, Notiz

## Setup

### 1. Dependencies installieren
```bash
npm install
```

### 2. Umgebungsvariablen konfigurieren
```bash
cp .env.example .env
# .env mit Supabase-Credentials befüllen
```

### 3. Supabase-Tabellen erstellen
SQL-Migration im Supabase SQL-Editor ausführen:
```
supabase/migrations.sql
```

### 4. Dev-Server starten
```bash
npm run dev
```

## Projektstruktur

```
src/
├── views/
│   ├── LoginView.jsx      # Magic Link Login
│   ├── PendingView.jsx    # Warte-/Registrierungsscreen
│   ├── DashboardView.jsx  # Hauptdashboard
│   ├── LogbuchView.jsx    # Bespannungs-Timeline
│   └── AdminView.jsx      # Admin-Panel
├── components/
│   ├── BottomNav.jsx      # Navigation
│   └── LoadingSpinner.jsx
├── lib/
│   └── supabase.js        # Supabase Client
└── App.jsx                # Routing & Auth-State
```

## Design

| Token | Wert |
|-------|------|
| Primärfarbe (Tennis-Grün) | `#0f7c3a` |
| Akzentfarbe (Gelb) | `#f4c430` |
| Hintergrund | `#fafaf7` |
| Font | system-ui |

---
*Winti Strings – Winterthur 🎾*
