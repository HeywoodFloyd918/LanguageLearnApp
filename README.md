# Armond Cards: Learn Languages

An Android flashcard app for learning **Hebrew, English and Spanish**, with a Russian or English interface. It is written in Java and is currently being tested before its Google Play release.

## Features

- **Word folders**: create, rename, merge and delete folders, with starter vocabulary to begin with
- **Word search**: translate a word, compare several translation options and save the ones you need
- **Six training modes**:
  - choose the correct word
  - write in the target language, in your native language, or in both
  - fill in the missing word in an AI-generated sentence, by choosing or by writing
- **Progress tracking**: a word counts as learned after five correct answers in a row
- **Pronunciation**: listen to words and sentences
- **Grammar reference** for each language
- **CSV import and export** of your words
- **Light and dark themes**

## Tech stack

- **Java 11**, Android SDK (min SDK 26)
- **Room** (SQLite) for local storage
- **OkHttp** and **Gson** for network requests
- **Azure Translator** for translation and dictionary lookup
- **Azure Speech** for text-to-speech
- **Groq API** for example sentences and Hebrew verb forms
- Material Components, RecyclerView

## Project structure

```
app/src/main/java/com/armondbear_cards_learn/
├── MainActivity.java    # folder list
├── data/                # Room entities, DAOs, database, starter vocabulary
├── ui/                  # search, word details, editing, grammar, settings
│   ├── adapter/         # RecyclerView adapters
│   └── training/        # training modes, session logic, sounds
└── util/                # translation, speech, AI and language helpers
```

## Getting started

1. Clone the repository and open it in Android Studio.
2. Add your own API keys to `local.properties` in the project root. This file is not committed. All five entries are used by the code:

```properties
GROQ_API_KEY=your_key
AZURE_TRANSLATOR_KEY=your_key
AZURE_TRANSLATOR_REGION=your_region
SPEECH_API_KEY=your_key
SPEECH_REGION=your_region
```

3. Run the `app` configuration on a device or emulator with Android 8.0 or later.

Search, pronunciation and sentence exercises need an internet connection. Saved words are stored on the device.
