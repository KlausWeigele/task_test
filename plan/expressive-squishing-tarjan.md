# Freelancer Platform - Grundgerüst

## Übersicht
Full-Stack Freelancer-Plattform mit Next.js, PostgreSQL/Prisma und NextAuth.

**Tech-Stack:**
- Next.js 14 (App Router) + TypeScript
- PostgreSQL + Prisma ORM
- NextAuth.js für Authentifizierung
- Tailwind CSS für UI
- pnpm als Package Manager

---

## Datenmodell

```
User (Auth)
├── id, email, password, role (COMPANY | FREELANCER)
│
├── Company (1:1)
│   ├── id, name, description, website
│   └── projects[] ──────────────────────┐
│                                        │
└── Freelancer (1:1)                     │
    ├── id, name, bio, skills[], hourlyRate
    └── applications[] ─────────────┐    │
                                    │    │
Project ◄───────────────────────────┼────┘
├── id, title, description          │
├── budget, skills[], status        │
├── companyId (FK)                  │
└── applications[] ◄────────────────┘

Application
├── id, message, status (PENDING | ACCEPTED | REJECTED)
├── projectId (FK)
└── freelancerId (FK)
```

---

## Projektstruktur

```
freelancer-platform/
├── prisma/
│   └── schema.prisma          # Datenmodell
├── src/
│   ├── app/
│   │   ├── layout.tsx         # Root Layout
│   │   ├── page.tsx           # Landing Page
│   │   ├── (auth)/
│   │   │   ├── login/
│   │   │   └── register/
│   │   ├── dashboard/
│   │   │   ├── company/       # Firmen-Dashboard
│   │   │   └── freelancer/    # Freelancer-Dashboard
│   │   ├── projects/
│   │   │   ├── page.tsx       # Projektliste
│   │   │   ├── [id]/          # Projektdetails
│   │   │   └── new/           # Projekt erstellen
│   │   └── api/
│   │       ├── auth/[...nextauth]/
│   │       ├── projects/
│   │       ├── applications/
│   │       └── users/
│   ├── components/
│   │   ├── ui/                # Basis-Komponenten
│   │   ├── forms/             # Formulare
│   │   └── layout/            # Header, Footer, Nav
│   ├── lib/
│   │   ├── prisma.ts          # Prisma Client
│   │   ├── auth.ts            # NextAuth Config
│   │   └── utils.ts
│   └── types/
│       └── index.ts           # TypeScript Types
├── .env.example
├── package.json
├── tsconfig.json
├── tailwind.config.ts
└── CLAUDE.md                  # Projekt-Dokumentation
```

---

## Implementierungsschritte

### 1. Projekt-Setup
- [ ] Next.js Projekt mit `pnpm create next-app`
- [ ] Prisma installieren und konfigurieren
- [ ] Tailwind CSS Setup
- [ ] Basis-Projektstruktur anlegen

### 2. Datenbank & Schema
- [ ] Prisma Schema definieren (User, Company, Freelancer, Project, Application)
- [ ] PostgreSQL Verbindung konfigurieren
- [ ] Migration ausführen

### 3. Authentifizierung
- [ ] NextAuth.js mit Credentials Provider
- [ ] Login/Register Seiten
- [ ] Session-Handling und Protected Routes

### 4. API Routes
- [ ] `POST/GET /api/projects` - Projekte erstellen/listen
- [ ] `GET/PUT/DELETE /api/projects/[id]` - Projekt CRUD
- [ ] `POST /api/applications` - Bewerbung einreichen
- [ ] `GET/PUT /api/applications/[id]` - Bewerbung verwalten

### 5. UI Komponenten
- [ ] Header mit Navigation und Auth-Status
- [ ] Projekt-Karte und Projekt-Liste
- [ ] Formulare: Projekt erstellen, Bewerbung, Register
- [ ] Dashboard-Views für Company und Freelancer

### 6. Seiten
- [ ] Landing Page
- [ ] Projektübersicht (öffentlich)
- [ ] Company Dashboard (eigene Projekte, Bewerbungen einsehen)
- [ ] Freelancer Dashboard (Bewerbungen, Profil)

---

## Verifizierung

1. **Setup testen:** `pnpm dev` startet ohne Fehler
2. **Auth testen:** Registrierung und Login funktionieren
3. **CRUD testen:**
   - Company kann Projekt erstellen
   - Freelancer sieht Projekte
   - Freelancer kann sich bewerben
   - Company sieht Bewerbungen
4. **Datenbank:** `pnpm prisma studio` zeigt korrekte Daten
