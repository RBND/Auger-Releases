# Contributing Translations to Auger & Auger-Client

Thank you for helping make **Auger** and **Auger-Client** accessible to players and server administrators worldwide!

Auger supports two easy ways for community members to contribute translations:
1. **In-Browser Web Portal (Easiest — No downloads or tools required)**
2. **Local Translation Template (For offline translators & immediate local testing)**

---

## Method 1: Web Translation Portal (Recommended for Most Users)

We use an online translation platform (**Weblate**) so you can translate directly from your web browser without touching any code or files:
- **Zero software to install**: Translate on desktop or mobile.
- **Side-by-side context**: View the original English string, UI context, and machine-translation suggestions.
- **Progress tracking**: Easily see which strings are missing or need review.
- **Automated sync**: Your approved translations are automatically submitted to the GitHub repository and included in the next Auger release.

> **Get Started**: Visit [Auger on Weblate](https://hosted.weblate.org/projects/auger/) *(or join our [Discord](https://discord.gg/cCNYpmHTQ) #translations channel)*.

---

## Method 2: Local Translation & Immediate In-App Testing

If you want to create a new language, test your translation live inside Auger before submitting, or translate offline, you can use the annotated translation template.

### Step 1: Get the Translation Template
You can find the ready-to-translate template files in the repository:
- **YAML Format (Text editor)**: [`templates/template.annotated.yml`](./templates/template.annotated.yml)
- **CSV Format (Excel / Google Sheets)**: [`templates/template.spreadsheet.csv`](./templates/template.spreadsheet.csv)

### Step 2: Edit Your Translation
1. In `template.annotated.yml`, set your language code and name at the top:
   ```yaml
   _locale_code: "nl"
   _locale_name: "Nederlands (Dutch)"
   ```
2. Replace the quoted English strings with your translations.
   ```yaml
   # English: "Bundle for Players"
   mods.bundle_players: "Bundel voor spelers"
   ```
   > ⚠️ **Important**: Keep placeholders like `%{count}`, `%{name}`, `%{shown}`, and `%{time}` intact in your translation.

### Step 3: Test Live in Auger
To test your translation immediately in the desktop application:
1. Save your file as `<your-locale-code>.yml` (for example, `nl.yml` or `es.yml`).
2. Copy it into Auger's local translations folder:
   - **Windows**: `%LOCALAPPDATA%\Auger\locales\` (or a `locales/` folder next to `Auger.exe`)
   - **Linux**: `~/.config/auger/locales/` (or a `locales/` folder next to `Auger`)
3. Open Auger, go to the language selector in the bottom left, and choose your language!

### Step 4: Submit Your Translation
Once you're happy with your translation, submit it to be included in the official release:
- **Via GitHub**: Open a Pull Request or create an Issue and attach your `.yml` file.
- **Via Discord**: Share your `.yml` file in the `#translations` channel on our [Discord](https://discord.gg/cCNYpmHTQ).
