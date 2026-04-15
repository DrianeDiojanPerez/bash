# MyApp — React Native (Expo)

A React Native app built with [Expo](https://expo.dev).

---

## Getting started after cloning

### 1. Prerequisites

Make sure you have **Node.js 18 or higher** installed.

```bash
node -v   # should print v18 or higher
npm -v
```

> Download Node.js from [nodejs.org](https://nodejs.org) if you don't have it yet.  
> Also install **Expo Go** on your phone — App Store (iOS) or Play Store (Android).

---

### 2. Clone the repo

```bash
git clone https://github.com/your-username/MyApp.git
cd MyApp
```

---

### 3. Install dependencies

```bash
npm install
```

> This installs everything listed in `package.json`, including the Expo CLI bundled inside the project. You do **not** need to install `expo-cli` globally.

---

### 4. Start the development server

```bash
npx expo start
```

A QR code will appear in the terminal. From here you can:

| Option | How |
|--------|-----|
| Open on your phone | Scan the QR code with the Expo Go app |
| Open iOS Simulator | Press `i` in the terminal |
| Open Android emulator | Press `a` in the terminal |

> Your phone and computer must be on the **same Wi-Fi network** for the QR code to work.

---

### 5. Useful dev shortcuts

While the server is running, press these keys in the terminal:

| Key | Action |
|-----|--------|
| `r` | Reload the app |
| `m` | Toggle the developer menu |
| `j` | Open the JavaScript debugger |
| `?` | Show all available shortcuts |

---

## Project structure

```
MyApp/
├── app/                  # Screens (file-based routing via Expo Router)
│   ├── _layout.tsx       # Root layout — shared navigation/tabs
│   └── index.tsx         # Home screen ( / )
├── assets/               # Images, fonts, icons
├── components/           # Reusable UI components
├── app.json              # App config (name, icon, splash screen, etc.)
└── package.json
```

---

## Installing new packages

Always use `npx expo install` instead of plain `npm install` — it picks the version that is compatible with your Expo SDK:

```bash
npx expo install expo-camera
npx expo install react-native-reanimated
```

---

## Building for production

Install the EAS CLI and log in:

```bash
npm install -g eas-cli
eas login
eas build:configure
```

Then build:

```bash
eas build --platform ios        # .ipa for App Store
eas build --platform android    # .aab for Play Store
eas build --platform all        # both at once
```

Submit to the stores:

```bash
eas submit --platform ios
eas submit --platform android
```

---

## Common issues

**QR code won't connect**  
Make sure your phone and computer are on the same Wi-Fi network. If it still fails, try pressing `s` in the terminal to switch to tunnel mode.

**`npx expo start` fails after pulling new changes**  
Run `npm install` again — a teammate may have added new dependencies.

**Stale cache issues**  
```bash
npx expo start --clear
```

---

## Learn more

- [Expo documentation](https://docs.expo.dev)
- [Expo Router](https://docs.expo.dev/router/introduction)
- [React Native docs](https://reactnative.dev)
- [EAS Build](https://docs.expo.dev/build/introduction)
