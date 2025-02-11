## How to Translate

### 1. Find the Localization Files
All translation files are located in the `src/_locales` folder of the project repository. Each language has its own subfolder following the [Mozilla i18n guidelines](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Internationalization). For example:

```
src/_locales/
  ├── en/messages.json  (English - default)
  ├── tr/messages.json  (Turkish)
  ├── de/messages.json  (German)
  ├── ...
```

### 2. Add or Update a Translation
1. Navigate to the `src/_locales` folder.
2. Find the language folder you want to edit, or create a new one using the appropriate language code (e.g., `de` for German).
3. Open `messages.json` inside that folder.
4. Each entry follows this structure:
   
   ```json
   {
     "key_name": {
       "message": "Translated text here"
     }
   }
   ```
5. Translate only the `message` value while keeping the `key_name` and `description` unchanged.
6. Save the file.

### 3. Test Your Translation
After adding a translation, you can test it by installing the extension locally in Firefox. For more information you can read [Building the project](https://github.com/enfyna/fx-new-tab/wiki/Building-the-project).

### 4. Submit Your Translation
If you’ve added or improved a translation:
- **Via GitHub**: Fork the repository, make your changes, and submit a pull request.
- **Via Issue Tracker**: Open an issue with the translated text if you’re unsure about editing the files.

## Language Codes
Use the appropriate [ISO 639-1 language codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes). Some common codes:
- `en` - English
- `es` - Spanish
- `de` - German
- `tr` - Turkish

## ChatGPT Translated Languages

Below languages are translated using ChatGPT:
* Spanish
* German

## Need Help?
If you have any questions, feel free to open an issue.
