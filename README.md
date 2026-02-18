# Growth Universe

Un'app mobile di crescita personale gamificata che trasforma il progresso quotidiano dell'utente nella costruzione visiva di un universo personale.

## Concept

Ogni giorno completato contribuisce alla crescita simbolica:
- 🌰 Ghianda (Giorni 1-30)
- 🌳 Quercia (Giorni 31-90)
- 🧱 Mattone (Giorni 91-180)
- 🏠 Casa (Giorni 181-300)
- 🌍 Universo completo (Giorni 301-365)

## Features

- **Obiettivi**: Imposta obiettivi annuali e mensili
- **Routine**: Inserisci la tua routine giornaliera
- **Gamification**: Accumula XP e livelli
- **Universo Visivo**: Vedi la tua crescita trasformarsi visivamente
- **AI Motivazionale**: Ricevi messaggi motivazionali personalizzati
- **Offline**: Funziona completamente offline

## Tech Stack

- React Native with Expo
- TypeScript
- Zustand (State Management)
- NativeWind (Tailwind for RN)
- AsyncStorage (Local Storage)

## Installazione

1. Installa Node.js (versione 18 o superiore)
2. Installa Expo CLI:
   ```bash
   npm install -g expo-cli
   ```
3. Naviga nella cartella del progetto:
   ```bash
   cd growth-universe
   ```
4. Installa le dipendenze:
   ```bash
   npm install
   ```
5. Avvia l'app:
   ```bash
   npm start
   ```

## Avvio su Dispositivo

### iOS
- Scarica l'app "Expo Go" dall'App Store
- Scansiona il QR code che appare nel terminale

### Android
- Scarica l'app "Expo Go" dal Play Store
- Scansiona il QR code che appare nel terminale

## Struttura del Progetto

```
growth-universe/
├── app/                    # File principali dell'app
│   ├── (auth)/            # Autenticazione
│   ├── (onboarding)/      # Onboarding flow
│   ├── (app)/             # App principale
│   ├── _layout.tsx        # Layout root
│   └── index.tsx          # Entry point
├── components/            # Componenti riutilizzabili
├── stores/               # Zustand stores
├── constants/            # Costanti e tipi
├── utils/                # Utility functions
└── assets/               # Immagini e assets
```

## Palette Colori (Caffè Design)

- **Cream**: #F5F1EB (Sfondo)
- **Coffee**: #8B6F4E (Primario)
- **Sage**: #8B9A7C (Secondario)
- **Terracotta**: #E07A5F (Accento)

## Licenza
