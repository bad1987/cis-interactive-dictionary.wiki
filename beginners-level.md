**Core Functionalities for Beginners (TypeScript Version):**

1.  **Search:** Input a word, fetch its definition from the API.
2.  **Display:** Show the word, phonetic (if available), and a *simplified* view of definitions (e.g., just the first part of speech and its first definition/example).
3.  **Pronunciation:** Basic Text-to-Speech (TTS) for the word.
4.  **Save/Unsave:** Ability to save a word locally (in memory initially, then add persistence).
5.  **Saved List:** A separate screen to view and remove saved words.
6.  **Basic Navigation:** Two tabs: "Search" and "Saved".

**Simplifications (Same as before):**

*   **State Management:** Start with basic `useState` within components. Then, introduce lifting state to a common ancestor (like the layout component) to share the `savedWords` list between screens. Only introduce Context API if absolutely necessary later, keeping it very simple.
*   **Persistence:** Begin with saved words only existing in memory while the app is open. Introduce `AsyncStorage` as a separate, later step to teach persistence.
*   **API Handling:** Focus on the success path. Handle basic loading states and simple error messages (e.g., "Word not found" or "Failed to fetch"). Don't worry about complex phonetic fallbacks initially.
*   **UI:** Use standard React Native components (`View`, `Text`, `TextInput`, `Button` or `TouchableOpacity`, `FlatList`). Avoid custom themed components, complex animations (like Parallax), or platform-specific UI like blur effects.
*   **Pronunciation:** Rely solely on `expo-speech` (TTS) which is simpler than handling API audio URLs and fallbacks with `expo-av`.
*   **Features Removed:** No Translation, Quiz, Word of the Day, Search History, Light/Dark mode support (stick to one theme).

---

**TypeScript Types/Interfaces:**

It's helpful to define the structure of the data you expect from the API and what you'll store. Create a file like `types.ts` or define these within the relevant component files.

```typescript
// types.ts (or within app/(tabs)/index.tsx)

export interface DictionaryDefinition {
  definition: string;
  example?: string; // Example might not always be present
  // We are ignoring synonyms and antonyms for simplicity
}

export interface DictionaryMeaning {
  partOfSpeech: string;
  definitions: DictionaryDefinition[];
  // We are ignoring synonyms and antonyms for simplicity
}

// Simplified structure focusing on what beginners will use
export interface DictionaryEntry {
  word: string;
  phonetic?: string; // Phonetic might not always be present
  meanings: DictionaryMeaning[];
  // We are ignoring phonetics array, sourceUrls etc. for simplicity
}

// Type for the state holding the fetched word data
export type WordDataType = DictionaryEntry | null;

// Type for the saved words array
export type SavedWordType = DictionaryEntry; // Use the same structure for saved words
```

---

**Step-by-Step Implementation Plan for Students (TypeScript):**

**Phase 1: Basic Search and Display**

1.  **Setup:**
    *   Create a new Expo project (default TypeScript template): `npx create-expo-app simple-dictionary-ts`
    *   Install necessary basic dependencies: `npx expo install expo-speech`
    *   Set up basic tab navigation using Expo Router:
        *   Create `app/(tabs)/index.tsx` (Search Screen)
        *   Create `app/(tabs)/saved.tsx` (Saved Words Screen)
        *   Create `app/(tabs)/_layout.tsx` to configure the `Tabs` navigator with two screens (using TypeScript syntax).

2.  **Search Screen UI (`app/(tabs)/index.tsx`):**
    *   Import necessary components from `react-native` and `react`.
    *   Import the types/interfaces defined above (or define them locally).
    *   Add a `TextInput` for the search term.
    *   Add a `Button` or `TouchableOpacity` to trigger the search.
    *   Add areas (`Text` components) to display the word, phonetic, and definition later.
    *   Use `useState` with TypeScript types:
        ```typescript
        import React, { useState } from 'react';
        import { View, TextInput, Button, Text, ActivityIndicator, StyleSheet } from 'react-native';
        import * as Speech from 'expo-speech';
        import { DictionaryEntry, WordDataType } from '@/types'; // Assuming types.ts is in root

        export default function SearchScreen() {
          const [searchTerm, setSearchTerm] = useState<string>('');
          const [wordData, setWordData] = useState<WordDataType>(null);
          const [isLoading, setIsLoading] = useState<boolean>(false);
          const [error, setError] = useState<string | null>(null);

          // ... rest of the component
        }
        ```

3.  **API Call:**
    *   Create an `async` function (`searchWord`) inside the `SearchScreen` component.
    *   Use `fetch` to call `https://api.dictionaryapi.dev/api/v2/entries/en/${searchTerm.trim()}`.
    *   Handle the response: check `response.ok`. If not ok, check status (e.g., 404 for "Not Found").
    *   Parse the JSON: `const data: DictionaryEntry[] = await response.json();` (Note: the API returns an array).
    *   Update state: `setWordData(data);` if successful, `setError(...)` otherwise. Reset error/data on new search.
    *   Implement basic `try...catch` block. Update `isLoading` state appropriately.

    **JSON Response Samples:**

    *   **Success (`https://api.dictionaryapi.dev/api/v2/entries/en/hello`):**
        ```json
        [
          {
            "word": "hello",
            "phonetic": "/həˈləʊ/",
            "phonetics": [
              { "text": "/həˈləʊ/", "audio": "//ssl.gstatic.com/dictionary/static/sounds/20200429/hello--_gb_1.mp3" },
              { "text": "/hɛˈləʊ/", "audio": "" }
            ],
            "origin": "early 19th century: variant of earlier hollo ; related to holla.",
            "meanings": [
              {
                "partOfSpeech": "exclamation",
                "definitions": [
                  {
                    "definition": "used as a greeting or to begin a phone conversation.",
                    "example": "hello there, Katie!",
                    "synonyms": [],
                    "antonyms": []
                  }
                ]
              },
              {
                "partOfSpeech": "noun",
                "definitions": [
                  {
                    "definition": "an utterance of ‘hello’; a greeting.",
                    "example": "she was getting polite nods and hellos from people",
                    "synonyms": [],
                    "antonyms": []
                  }
                ]
              },
              {
                "partOfSpeech": "verb",
                "definitions": [
                  {
                    "definition": "say or shout ‘hello’.",
                    "example": "I pressed the phone button and helloed",
                    "synonyms": [],
                    "antonyms": []
                  }
                ]
              }
            ]
          }
        ]
        ```
    *   **Not Found (`https://api.dictionaryapi.dev/api/v2/entries/en/nonexistentword`):** (Status Code: 404)
        ```json
        {
          "title": "No Definitions Found",
          "message": "Sorry pal, we couldn't find definitions for the word you were looking for.",
          "resolution": "You can try the search again at later time or head to the web instead."
        }
        ```

4.  **Display Results:**
    *   Conditionally render based on `isLoading`, `error`, and `wordData`.
    *   If `wordData` exists, display:
        *   `wordData.word`
        *   `wordData.phonetic` (check if it exists first: `wordData.phonetic && <Text>...`)
        *   Map through `wordData.meanings` (or just show the first one for simplicity):
            *   Display `meaning.partOfSpeech`.
            *   Map through `meaning.definitions` (or just show the first one):
                *   Display `definition.definition`.
                *   Display `definition.example` (check if it exists).
    *   Example snippet for displaying the first meaning and definition:
        ```typescript
        {wordData && !isLoading && !error && (
          <View>
            <Text style={styles.word}>{wordData.word}</Text>
            {wordData.phonetic && <Text style={styles.phonetic}>{wordData.phonetic}</Text>}
            {wordData.meanings.length > 0 && (
              <View style={styles.meaningBlock}>
                <Text style={styles.partOfSpeech}>{wordData.meanings[0].partOfSpeech}</Text>
                {wordData.meanings[0].definitions.length > 0 && (
                  <View>
                    <Text style={styles.definition}>
                      1. {wordData.meanings[0].definitions[0].definition}
                    </Text>
                    {wordData.meanings[0].definitions[0].example && (
                      <Text style={styles.example}>
                        Example: "{wordData.meanings[0].definitions[0].example}"
                      </Text>
                    )}
                  </View>
                )}
              </View>
            )}
            {/* Speak Button */}
            {/* Save Button */}
          </View>
        )}
        ```

5.  **Pronunciation (TTS):**
    *   Add a "Speak" button, visible only when `wordData` exists.
    *   On press, call `Speech.speak(wordData.word)`.

**Phase 2: Saving Words (In-Memory)**

1.  **Lift State (`app/(tabs)/_layout.tsx`):**
    *   Import `useState` and the `SavedWordType` interface.
    *   Introduce state in `TabLayout`: `const [savedWords, setSavedWords] = useState<SavedWordType[]>([]);`
    *   Create `addWord` and `removeWord` functions within `TabLayout`. `addWord` should accept a `SavedWordType` parameter. `removeWord` accepts a `string` (the word to remove).
    *   Pass state and functions down. Using `initialParams` in `Tabs.Screen` is tricky with functions and complex objects. **Recommendation for beginners using TypeScript:** Introduce a very simple React Context here.
        *   Create `context/SavedWordsContext.tsx`.
        *   Define the context type (`SavedWordsContextType`) including `savedWords`, `addWord`, `removeWord`, `isWordSaved`.
        *   Create the `SavedWordsProvider` managing the state and functions.
        *   Wrap the `<Tabs>` component in `_layout.tsx` with `<SavedWordsProvider>`.
        *   Create a `useSavedWords` hook.
2.  **Search Screen (`app/(tabs)/index.tsx`):**
    *   Import and use the `useSavedWords` hook: `const { savedWords, addWord, isWordSaved } = useSavedWords();`
    *   Add a "Save" / "Unsave" button (or toggle icon).
    *   Check if the word is saved: `const isSaved = wordData ? isWordSaved(wordData.word) : false;`
    *   Conditionally display button text/style based on `isSaved`.
    *   On press, call `addWord(wordData)` if `wordData` exists and is not saved. (Consider adding `removeWord` functionality here too for an "Unsave" action).
3.  **Saved Screen (`app/(tabs)/saved.tsx`):**
    *   Import and use the `useSavedWords` hook: `const { savedWords, removeWord } = useSavedWords();`
    *   Use a `FlatList<SavedWordType>` to display `savedWords`.
    *   `renderItem` function receives `{ item }: { item: SavedWordType }`.
    *   Render each item showing `item.word`.
    *   Add a "Remove" button next to each item that calls `removeWord(item.word)`.

**Phase 3: Persistence (Optional Extension)**

1.  **Install AsyncStorage:** `npx expo install @react-native-async-storage/async-storage`
2.  **Modify Context (`context/SavedWordsContext.tsx`):**
    *   Import `AsyncStorage`.
    *   Import `useEffect`.
    *   Add loading state: `const [isLoading, setIsLoading] = useState<boolean>(true);`
    *   **Load on Mount:** Use `useEffect(() => { ... }, []);` to call an async function that:
        *   Reads the 'savedWords' key from `AsyncStorage`.
        *   Parses the JSON string (if it exists) into `SavedWordType[]`.
        *   Updates the `savedWords` state.
        *   Sets `isLoading` to `false`.
        *   Includes error handling (`try...catch...finally`).
    *   **Save on Change:** Use `useEffect(() => { ... }, [savedWords, isLoading]);` to call an async function that:
        *   Checks if `isLoading` is `false` (to prevent saving during initial load).
        *   Stringifies the `savedWords` state.
        *   Writes the JSON string to the 'savedWords' key in `AsyncStorage`.
        *   Includes error handling.