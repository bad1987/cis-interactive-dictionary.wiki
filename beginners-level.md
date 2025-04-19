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


***
Step-by-step implementation guide for **Phase 1** based on the corrected plan. This will get your students a functional search screen that displays basic word information and speaks the word.

---

**Phase 1 Implementation: Basic Search and Display**

**Step 1.1: Project Setup**

*   Open your terminal or command prompt.
*   Run the command to create a new Expo project using the default TypeScript template:
    ```bash
    npx create-expo-app simple-dictionary-ts
    ```
*   Navigate into the newly created project directory:
    ```bash
    cd simple-dictionary-ts
    ```
*   Install the `expo-speech` package:
    ```bash
    npx expo install expo-speech
    ```

**Step 1.2: File Structure & Navigation Setup**

*   Expo Router uses a file-based system. Ensure your `app` directory looks like this (Expo might create some of this automatically):
    ```
    simple-dictionary-ts/
    ├── app/
    │   ├── (tabs)/
    │   │   ├── _layout.tsx   # Configures the tab navigator
    │   │   ├── index.tsx     # Search Screen (Screen 1)
    │   │   └── saved.tsx     # Saved Words Screen (Screen 2 - Placeholder for now)
    │   ├── _layout.tsx       # Root layout (usually exists)
    │   └── +not-found.tsx    # Optional: Not found screen
    ├── assets/
    ├── components/
    └── ... (other project files)
    ```
*   **Configure the Tab Layout (`app/(tabs)/_layout.tsx`):**
    Replace the contents of `app/(tabs)/_layout.tsx` with the following code. This sets up two tabs: "Search" and "Saved".

    ```typescript
    // app/(tabs)/_layout.tsx
    import { Tabs } from 'expo-router';
    import React from 'react';

    // If you want icons later, you'd import them here
    // import { Ionicons } from '@expo/vector-icons'; // Example

    export default function TabLayout() {
      return (
        <Tabs
          screenOptions={{
            headerShown: false, // Hide the header for simplicity
            tabBarActiveTintColor: 'blue', // Simple styling
            tabBarInactiveTintColor: 'gray',
          }}>
          <Tabs.Screen
            name="index" // This matches the filename index.tsx
            options={{
              title: 'Search',
              // Example of adding an icon later:
              // tabBarIcon: ({ color, size }) => <Ionicons name="search" size={size} color={color} />,
            }}
          />
          <Tabs.Screen
            name="saved" // This matches the filename saved.tsx
            options={{
              title: 'Saved',
               // Example of adding an icon later:
              // tabBarIcon: ({ color, size }) => <Ionicons name="bookmark" size={size} color={color} />,
            }}
          />
        </Tabs>
      );
    }
    ```
*   **Create Placeholder Saved Screen (`app/(tabs)/saved.tsx`):**
    Create this file with basic placeholder content for now. We'll implement it in Phase 2.

    ```typescript
    // app/(tabs)/saved.tsx
    import React from 'react';
    import { View, Text, StyleSheet } from 'react-native';

    export default function SavedScreen() {
      return (
        <View style={styles.container}>
          <Text style={styles.title}>Saved Words</Text>
          <Text>Saved words will appear here.</Text>
        </View>
      );
    }

    const styles = StyleSheet.create({
      container: {
        flex: 1,
        padding: 20,
        paddingTop: 60, // Add padding for status bar area
        alignItems: 'center',
      },
      title: {
        fontSize: 24,
        fontWeight: 'bold',
        marginBottom: 20,
      },
    });
    ```

**Step 1.3: Define Types**

*   Create a new file named `types.ts` in the root of your project (or inside a `src` folder if you prefer).
*   Add the following interfaces:

    ```typescript
    // types.ts

    export interface DictionaryDefinition {
      definition: string;
      example?: string;
    }

    export interface DictionaryMeaning {
      partOfSpeech: string;
      definitions: DictionaryDefinition[];
    }

    export interface DictionaryEntry {
      word: string;
      phonetic?: string;
      meanings: DictionaryMeaning[];
      // phonetics array could be added later if needed
    }

    // Type for the state holding the single fetched dictionary entry, or null
    export type WordDataType = DictionaryEntry | null;

    // Type for the saved words array (will be used in Phase 2)
    export type SavedWordType = DictionaryEntry;
    ```

**Step 1.4: Search Screen UI & State (`app/(tabs)/index.tsx`)**

*   Open `app/(tabs)/index.tsx`.
*   Replace its content with the following initial setup, including state variables and basic UI elements:

    ```typescript
    // app/(tabs)/index.tsx
    import React, { useState } from 'react';
    import {
      View,
      TextInput,
      Button,
      Text,
      ActivityIndicator,
      StyleSheet,
      ScrollView, // Import ScrollView for results
      Keyboard, // Import Keyboard
      TouchableWithoutFeedback // Import for dismissing keyboard
    } from 'react-native';
    import * as Speech from 'expo-speech';
    import { DictionaryEntry, WordDataType } from '@/types'; // Adjust path if needed ('../types')

    export default function SearchScreen() {
      const [searchTerm, setSearchTerm] = useState<string>('');
      const [wordData, setWordData] = useState<WordDataType>(null);
      const [isLoading, setIsLoading] = useState<boolean>(false);
      const [error, setError] = useState<string | null>(null);

      // --- API Call function will go here (Step 1.5) ---
      const searchWord = async () => {
         // Implementation in next step
      };

      // --- Speak function will go here (Step 1.7) ---
      const speakWord = () => {
         // Implementation later
      };

      // Function to dismiss keyboard
      const dismissKeyboard = () => {
        Keyboard.dismiss();
      };

      return (
        // Wrap with TouchableWithoutFeedback to dismiss keyboard on tap outside
        <TouchableWithoutFeedback onPress={dismissKeyboard}>
          <View style={styles.container}>
            <Text style={styles.title}>Dictionary Search</Text>
            <View style={styles.searchSection}>
              <TextInput
                style={styles.input}
                placeholder="Enter a word"
                value={searchTerm}
                onChangeText={setSearchTerm}
                autoCapitalize="none"
                onSubmitEditing={searchWord} // Allow searching via keyboard return key
              />
              <Button title="Search" onPress={searchWord} disabled={isLoading} />
            </View>

            {/* Display Area */}
            <ScrollView contentContainerStyle={styles.resultsScrollContainer}>
              {isLoading && <ActivityIndicator size="large" style={styles.indicator} />}
              {error && <Text style={styles.errorText}>{error}</Text>}

              {/* --- Results Display Logic will go here (Step 1.6) --- */}

            </ScrollView>
          </View>
        </TouchableWithoutFeedback>
      );
    }

    // Basic Styles
    const styles = StyleSheet.create({
      container: {
        flex: 1,
        padding: 20,
        paddingTop: 60, // Adjust for status bar
      },
      title: {
        fontSize: 24,
        fontWeight: 'bold',
        marginBottom: 20,
        textAlign: 'center',
      },
      searchSection: {
        flexDirection: 'row',
        marginBottom: 20,
        alignItems: 'center',
      },
      input: {
        flex: 1,
        borderWidth: 1,
        borderColor: 'gray',
        padding: 10,
        marginRight: 10,
        borderRadius: 5,
      },
      resultsScrollContainer: {
        flexGrow: 1, // Allows ScrollView to take height
      },
      indicator: {
        marginTop: 50,
      },
      errorText: {
        color: 'red',
        marginTop: 10,
        textAlign: 'center',
      },
      // Styles for results (will be used in Step 1.6)
      resultsContainer: {
         marginTop: 20,
      },
      word: {
        fontSize: 28,
        fontWeight: 'bold',
        marginBottom: 5,
      },
      phonetic: {
        fontSize: 18,
        fontStyle: 'italic',
        color: 'grey',
        marginBottom: 15,
      },
      meaningBlock: {
        marginTop: 15,
        marginBottom: 10,
        borderTopWidth: 1,
        borderTopColor: '#eee',
        paddingTop: 10,
      },
      partOfSpeech: {
        fontSize: 20,
        fontWeight: 'bold',
        marginBottom: 5,
        color: '#333',
      },
      definition: {
        fontSize: 16,
        marginLeft: 10,
        marginBottom: 5,
        lineHeight: 22,
      },
      example: {
        fontSize: 15,
        marginLeft: 20,
        fontStyle: 'italic',
        color: 'darkgrey',
        marginBottom: 10,
      },
    });
    ```

**Step 1.5: Implement API Call (`app/(tabs)/index.tsx`)**

*   Add the `searchWord` function inside the `SearchScreen` component:

    ```typescript
    // Inside SearchScreen component:

    const searchWord = async () => {
      if (!searchTerm.trim()) {
        setError("Please enter a word."); // Basic validation
        return;
      }
      dismissKeyboard(); // Dismiss keyboard on search
      setIsLoading(true);
      setError(null);
      setWordData(null);

      try {
        const response = await fetch(`https://api.dictionaryapi.dev/api/v2/entries/en/${searchTerm.trim()}`);

        if (!response.ok) {
          if (response.status === 404) {
            throw new Error(`No definitions found for "${searchTerm.trim()}"`);
          }
          throw new Error('Failed to fetch definition. Status: ' + response.status);
        }

        const dataArray: DictionaryEntry[] = await response.json();

        if (dataArray && dataArray.length > 0) {
          setWordData(dataArray[0]); // Set state with the first entry
        } else {
          throw new Error(`No definitions found for "${searchTerm.trim()}"`);
        }

      } catch (err) {
        if (err instanceof Error) {
          setError(err.message);
        } else {
          setError('An unknown error occurred');
        }
        setWordData(null);
      } finally {
        setIsLoading(false);
      }
    };
    ```

**Step 1.6: Implement Display Logic (`app/(tabs)/index.tsx`)**

*   Inside the `return` statement of `SearchScreen`, replace the comment `{/* --- Results Display Logic will go here (Step 1.6) --- */}` with the actual rendering logic:

    ```typescript
    // Inside the return statement, within the <ScrollView>:

    {/* --- Results Display Logic --- */}
    {wordData && !isLoading && !error && (
      <View style={styles.resultsContainer}>
        {/* Word */}
        <Text style={styles.word}>{wordData.word}</Text>

        {/* Phonetic (Optional) */}
        {wordData.phonetic && (
          <Text style={styles.phonetic}>{wordData.phonetic}</Text>
        )}

        {/* Speak Button (Added in next step) */}
        <Button title="Speak Word" onPress={speakWord} />

        {/* Display First Meaning */}
        {wordData.meanings?.[0] && (
          <View style={styles.meaningBlock}>
            <Text style={styles.partOfSpeech}>
              {wordData.meanings[0].partOfSpeech}
            </Text>

            {/* Display First Definition of First Meaning */}
            {wordData.meanings[0].definitions?.[0] && (
              <View>
                <Text style={styles.definition}>
                  1. {wordData.meanings[0].definitions[0].definition}
                </Text>
                {/* Display Example (Optional) */}
                {wordData.meanings[0].definitions[0].example && (
                  <Text style={styles.example}>
                    Example: "{wordData.meanings[0].definitions[0].example}"
                  </Text>
                )}
              </View>
            )}
          </View>
        )}
        {/* Save Button will be added in Phase 2 */}
      </View>
    )}
    {/* --- End of Results Display Logic --- */}
    ```

**Step 1.7: Implement Pronunciation (`app/(tabs)/index.tsx`)**

*   Add the `speakWord` function inside the `SearchScreen` component:

    ```typescript
    // Inside SearchScreen component:

    const speakWord = () => {
      if (wordData?.word) {
        Speech.speak(wordData.word);
      } else {
        console.log("No word data to speak"); // Or show an alert
      }
    };
    ```
*   Ensure the "Speak Word" button added in the previous step is present within the `wordData && ...` block.

---

**End of Phase 1**

At this point, students should have a functional app with two tabs. The "Search" tab allows them to:

*   Enter a word.
*   Tap "Search" to fetch data.
*   See loading and error states.
*   View the word, phonetic (if available), the first part of speech, and its first definition/example.
*   Tap "Speak Word" to hear the word pronounced using TTS.

The "Saved" tab is just a placeholder. Phase 2 will focus on adding the save functionality and displaying saved words.



***

Step-by-step implementation guide for **Phase 2**, focusing on adding the in-memory save/unsave functionality and displaying the saved words list using React Context.

---

**Phase 2 Implementation: Saving Words (In-Memory) & Saved List**

**Pre-requisite:** Ensure Phase 1 is completed and working.

**Step 2.1: Create the Saved Words Context**

*   Create a new folder named `context` in the root of your project (alongside `app`, `assets`, etc.).
*   Inside the `context` folder, create a new file named `SavedWordsContext.tsx`.
*   Add the following code to define the context, provider, and hook:

    ```typescript
    // context/SavedWordsContext.tsx
    import React, { createContext, useState, useContext, ReactNode } from 'react';
    import { SavedWordType } from '@/types'; // Adjust path if needed ('../types')

    // 1. Define the shape of the context data
    interface SavedWordsContextType {
      savedWords: SavedWordType[];
      addWord: (word: SavedWordType) => void;
      removeWord: (wordText: string) => void;
      isWordSaved: (wordText: string) => boolean;
    }

    // 2. Create the context with default values matching the interface
    // These defaults are placeholders and won't be used directly if the Provider wraps the app
    const SavedWordsContext = createContext<SavedWordsContextType>({
      savedWords: [],
      addWord: () => console.warn('addWord function not ready'),
      removeWord: () => console.warn('removeWord function not ready'),
      isWordSaved: () => false,
    });

    // 3. Create a custom hook for easy consumption
    export const useSavedWords = () => useContext(SavedWordsContext);

    // 4. Create the Provider component
    export const SavedWordsProvider = ({ children }: { children: ReactNode }) => {
      // State to hold the saved words (in-memory for now)
      const [savedWords, setSavedWords] = useState<SavedWordType[]>([]);

      // Function to add a word (if not already saved)
      const addWord = (wordToAdd: SavedWordType) => {
        // Check for duplicates (case-insensitive)
        const alreadyExists = savedWords.some(
          word => word.word.toLowerCase() === wordToAdd.word.toLowerCase()
        );
        if (!alreadyExists) {
          setSavedWords(prevWords => [...prevWords, wordToAdd]);
          console.log(`Saved: ${wordToAdd.word}`); // For debugging
        } else {
           console.log(`${wordToAdd.word} already saved.`); // For debugging
        }
      };

      // Function to remove a word by its text (case-insensitive)
      const removeWord = (wordTextToRemove: string) => {
        setSavedWords(prevWords =>
          prevWords.filter(
            word => word.word.toLowerCase() !== wordTextToRemove.toLowerCase()
          )
        );
         console.log(`Removed: ${wordTextToRemove}`); // For debugging
      };

      // Function to check if a word is saved (case-insensitive)
      const isWordSaved = (wordTextToCheck: string): boolean => {
        return savedWords.some(
          word => word.word.toLowerCase() === wordTextToCheck.toLowerCase()
        );
      };

      // The value provided by the context
      const contextValue: SavedWordsContextType = {
        savedWords,
        addWord,
        removeWord,
        isWordSaved,
      };

      // Phase 3 will add useEffects here for AsyncStorage

      return (
        <SavedWordsContext.Provider value={contextValue}>
          {children}
        </SavedWordsContext.Provider>
      );
    };
    ```

**Step 2.2: Apply the Context Provider**

*   Modify the Tab Layout file (`app/(tabs)/_layout.tsx`) to wrap the `<Tabs>` component with the `SavedWordsProvider`.

    ```typescript
    // app/(tabs)/_layout.tsx
    import { Tabs } from 'expo-router';
    import React from 'react';
    import { SavedWordsProvider } from '@/context/SavedWordsContext'; // Adjust path ('../../context/SavedWordsContext')

    export default function TabLayout() {
      return (
        // Wrap Tabs with the Provider
        <SavedWordsProvider>
          <Tabs
            screenOptions={{
              headerShown: false,
              tabBarActiveTintColor: 'blue',
              tabBarInactiveTintColor: 'gray',
            }}>
            <Tabs.Screen
              name="index"
              options={{ title: 'Search' }}
            />
            <Tabs.Screen
              name="saved"
              options={{ title: 'Saved' }}
            />
          </Tabs>
        </SavedWordsProvider>
      );
    }
    ```

**Step 2.3: Use Context in Search Screen (`app/(tabs)/index.tsx`)**

*   Import the `useSavedWords` hook.
*   Get the context values (`addWord`, `removeWord`, `isWordSaved`).
*   Implement the `handleSaveToggle` function.
*   Add the Save/Unsave button to the UI.

    ```typescript
    // app/(tabs)/index.tsx
    import React, { useState } from 'react';
    import {
      View, TextInput, Button, Text, ActivityIndicator, StyleSheet, ScrollView,
      Keyboard, TouchableWithoutFeedback
    } from 'react-native';
    import * as Speech from 'expo-speech';
    import { DictionaryEntry, WordDataType } from '@/types'; // Adjust path if needed
    import { useSavedWords } from '@/context/SavedWordsContext'; // Import the hook

    export default function SearchScreen() {
      const [searchTerm, setSearchTerm] = useState<string>('');
      const [wordData, setWordData] = useState<WordDataType>(null);
      const [isLoading, setIsLoading] = useState<boolean>(false);
      const [error, setError] = useState<string | null>(null);

      // Get values from context
      const { addWord, removeWord, isWordSaved } = useSavedWords();

      const searchWord = async () => { /* ... (from Phase 1) ... */ };
      const speakWord = () => { /* ... (from Phase 1) ... */ };
      const dismissKeyboard = () => { Keyboard.dismiss(); };

      // --- NEW: Determine if the current word is saved ---
      const isSaved = wordData ? isWordSaved(wordData.word) : false;

      // --- NEW: Handler for the Save/Unsave button ---
      const handleSaveToggle = () => {
        if (!wordData) {
          console.warn("Cannot save/unsave without word data.");
          return;
        }

        if (isSaved) {
          removeWord(wordData.word);
        } else {
          addWord(wordData); // Pass the whole wordData object
        }
      };

      return (
        <TouchableWithoutFeedback onPress={dismissKeyboard}>
          <View style={styles.container}>
            {/* ... Search Input and Button ... */}
            <Text style={styles.title}>Dictionary Search</Text>
            <View style={styles.searchSection}>
              <TextInput
                style={styles.input}
                placeholder="Enter a word"
                value={searchTerm}
                onChangeText={setSearchTerm}
                autoCapitalize="none"
                onSubmitEditing={searchWord}
              />
              <Button title="Search" onPress={searchWord} disabled={isLoading} />
            </View>

            <ScrollView contentContainerStyle={styles.resultsScrollContainer}>
              {isLoading && <ActivityIndicator size="large" style={styles.indicator} />}
              {error && <Text style={styles.errorText}>{error}</Text>}

              {wordData && !isLoading && !error && (
                <View style={styles.resultsContainer}>
                  {/* ... Word, Phonetic, Speak Button ... */}
                   <Text style={styles.word}>{wordData.word}</Text>
                   {wordData.phonetic && <Text style={styles.phonetic}>{wordData.phonetic}</Text>}
                   <Button title="Speak Word" onPress={speakWord} />

                  {/* --- NEW: Save/Unsave Button --- */}
                  <View style={styles.buttonSpacing}>
                    <Button
                      title={isSaved ? "Unsave Word" : "Save Word"}
                      onPress={handleSaveToggle}
                      color={isSaved ? "red" : "green"} // Optional styling
                    />
                  </View>
                  {/* --- End of Save/Unsave Button --- */}


                  {/* ... Meaning and Definition Display ... */}
                  {wordData.meanings?.[0] && (
                    <View style={styles.meaningBlock}>
                      {/* ... partOfSpeech, definition, example ... */}
                       <Text style={styles.partOfSpeech}>{wordData.meanings[0].partOfSpeech}</Text>
                       {wordData.meanings[0].definitions?.[0] && (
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
                </View>
              )}
            </ScrollView>
          </View>
        </TouchableWithoutFeedback>
      );
    }

    // Add/update styles
    const styles = StyleSheet.create({
      // ... (previous styles) ...
      buttonSpacing: {
        marginTop: 10,
        marginBottom: 15,
      },
      resultsContainer: {
         marginTop: 20,
      },
      word: { fontSize: 28, fontWeight: 'bold', marginBottom: 5 },
      phonetic: { fontSize: 18, fontStyle: 'italic', color: 'grey', marginBottom: 15 },
      meaningBlock: { marginTop: 15, marginBottom: 10, borderTopWidth: 1, borderTopColor: '#eee', paddingTop: 10 },
      partOfSpeech: { fontSize: 20, fontWeight: 'bold', marginBottom: 5, color: '#333' },
      definition: { fontSize: 16, marginLeft: 10, marginBottom: 5, lineHeight: 22 },
      example: { fontSize: 15, marginLeft: 20, fontStyle: 'italic', color: 'darkgrey', marginBottom: 10 },
    });
    ```

**Step 2.4: Implement Saved Screen (`app/(tabs)/saved.tsx`)**

*   Replace the placeholder content with the actual implementation using `FlatList` and the context.

    ```typescript
    // app/(tabs)/saved.tsx
    import React from 'react';
    import { View, Text, StyleSheet, FlatList, Button, Alert } from 'react-native';
    import { useSavedWords } from '@/context/SavedWordsContext'; // Adjust path ('../../context/SavedWordsContext')
    import { SavedWordType } from '@/types'; // Adjust path ('../../types')

    export default function SavedScreen() {
      // Get saved words and remove function from context
      const { savedWords, removeWord } = useSavedWords();

      // Function to handle removal confirmation
      const handleRemovePress = (wordText: string) => {
        Alert.alert(
          "Remove Word",
          `Are you sure you want to remove "${wordText}"?`,
          [
            { text: "Cancel", style: "cancel" },
            { text: "Remove", style: "destructive", onPress: () => removeWord(wordText) }
          ]
        );
      };

      // How to render each item in the list
      const renderItem = ({ item }: { item: SavedWordType }) => (
        <View style={styles.savedItem}>
          <Text style={styles.savedWordText}>{item.word}</Text>
          <Button
            title="Remove"
            onPress={() => handleRemovePress(item.word)}
            color="red"
          />
        </View>
      );

      return (
        <View style={styles.container}>
          <Text style={styles.title}>Saved Words</Text>

          {savedWords.length === 0 ? (
            <Text style={styles.emptyText}>You haven't saved any words yet.</Text>
          ) : (
            <FlatList
              data={savedWords}
              renderItem={renderItem}
              keyExtractor={(item) => item.word} // Use the word itself as the key
              style={styles.list}
            />
          )}
        </View>
      );
    }

    const styles = StyleSheet.create({
      container: {
        flex: 1,
        padding: 20,
        paddingTop: 60,
      },
      title: {
        fontSize: 24,
        fontWeight: 'bold',
        marginBottom: 20,
        textAlign: 'center',
      },
      emptyText: {
        textAlign: 'center',
        marginTop: 50,
        fontSize: 16,
        color: 'grey',
      },
      list: {
        flex: 1, // Make FlatList take available space
      },
      savedItem: {
        flexDirection: 'row',
        justifyContent: 'space-between',
        alignItems: 'center',
        paddingVertical: 15,
        borderBottomWidth: 1,
        borderBottomColor: '#eee',
      },
      savedWordText: {
        fontSize: 18,
      },
    });
    ```

---

**End of Phase 2**

After completing this phase, students should be able to:

*   Search for a word and see its basic definition/phonetic.
*   Tap "Save Word" to add it to an in-memory list. The button should change to "Unsave Word".
*   Tap "Unsave Word" to remove it from the list.
*   Navigate to the "Saved" tab.
*   See a list of all the words they have saved during the current app session.
*   Tap "Remove" next to a word on the Saved screen (with confirmation) to remove it from the list (this change will also reflect back on the Search screen if the same word is displayed there).

The next logical step (Phase 3) would be to make the `savedWords` list persist using `AsyncStorage`.



***

Step-by-step implementation guide for **Phase 3**, which adds persistence to the saved words list using `AsyncStorage`.

---

**Phase 3 Implementation: Persistence with AsyncStorage**

**Pre-requisites:** Ensure Phase 1 and Phase 2 are completed and working correctly. The app should currently save words in memory, and the list should reset when the app closes.

**Step 3.1: Install AsyncStorage Package**

*   In your terminal, make sure you are in the project directory (`simple-dictionary-ts`).
*   Run the installation command:
    ```bash
    npx expo install @react-native-async-storage/async-storage
    ```

**Step 3.2: Modify the Saved Words Context (`context/SavedWordsContext.tsx`)**

*   Open the `context/SavedWordsContext.tsx` file.
*   Import `useEffect` from `react` and `AsyncStorage` from the installed package.
*   Add an `isLoading` state to manage the initial loading process.
*   Implement two `useEffect` hooks: one to load data when the provider mounts, and another to save data whenever the `savedWords` state changes.

```typescript
// context/SavedWordsContext.tsx
import React, {
  createContext,
  useState,
  useContext,
  ReactNode,
  useEffect // Import useEffect
} from 'react';
import AsyncStorage from '@react-native-async-storage/async-storage'; // Import AsyncStorage
import { SavedWordType } from '@/types'; // Adjust path if needed

// --- ContextType definition remains the same ---
interface SavedWordsContextType {
  savedWords: SavedWordType[];
  addWord: (word: SavedWordType) => void;
  removeWord: (wordText: string) => void;
  isWordSaved: (wordText: string) => boolean;
  isLoading: boolean; // Add isLoading to the context type
}

// --- Context creation with default values (add isLoading) ---
const SavedWordsContext = createContext<SavedWordsContextType>({
  savedWords: [],
  addWord: () => console.warn('addWord function not ready'),
  removeWord: () => console.warn('removeWord function not ready'),
  isWordSaved: () => false,
  isLoading: true, // Default isLoading to true
});

export const useSavedWords = () => useContext(SavedWordsContext);

// --- Provider Component Modifications ---
export const SavedWordsProvider = ({ children }: { children: ReactNode }) => {
  const [savedWords, setSavedWords] = useState<SavedWordType[]>([]);
  // --- NEW: Add isLoading state ---
  const [isLoading, setIsLoading] = useState<boolean>(true);

  const STORAGE_KEY = 'savedWords'; // Define a key for storage

  // --- NEW: useEffect to LOAD saved words on mount ---
  useEffect(() => {
    const loadSavedWords = async () => {
      try {
        const savedWordsJson = await AsyncStorage.getItem(STORAGE_KEY);
        if (savedWordsJson !== null) {
          const loadedWords: SavedWordType[] = JSON.parse(savedWordsJson);
          setSavedWords(loadedWords);
          console.log('Loaded saved words:', loadedWords.length);
        } else {
          console.log('No saved words found in storage.');
        }
      } catch (error) {
        console.error('Failed to load saved words from storage:', error);
        // Optionally clear storage if parsing fails? Or just start fresh.
        setSavedWords([]);
      } finally {
        setIsLoading(false); // Loading finished, whether successful or not
      }
    };

    loadSavedWords();
  }, []); // Empty dependency array means this runs only once on mount

  // --- NEW: useEffect to SAVE saved words when they change ---
  useEffect(() => {
    // Don't save during the initial loading phase
    if (!isLoading) {
      const saveWords = async () => {
        try {
          const savedWordsJson = JSON.stringify(savedWords);
          await AsyncStorage.setItem(STORAGE_KEY, savedWordsJson);
          console.log('Saved words to storage:', savedWords.length);
        } catch (error) {
          console.error('Failed to save words to storage:', error);
        }
      };
      saveWords();
    }
  }, [savedWords, isLoading]); // Run this effect when savedWords or isLoading changes

  // --- addWord, removeWord, isWordSaved functions remain the same ---
  const addWord = (wordToAdd: SavedWordType) => {
    const alreadyExists = savedWords.some(
      word => word.word.toLowerCase() === wordToAdd.word.toLowerCase()
    );
    if (!alreadyExists) {
      setSavedWords(prevWords => [...prevWords, wordToAdd]);
      // Saving will happen automatically via the useEffect hook
    } else {
       console.log(`${wordToAdd.word} already saved.`);
    }
  };

  const removeWord = (wordTextToRemove: string) => {
    setSavedWords(prevWords =>
      prevWords.filter(
        word => word.word.toLowerCase() !== wordTextToRemove.toLowerCase()
      )
    );
    // Saving will happen automatically via the useEffect hook
  };

  const isWordSaved = (wordTextToCheck: string): boolean => {
    return savedWords.some(
      word => word.word.toLowerCase() === wordTextToCheck.toLowerCase()
    );
  };

  // --- Update the context value to include isLoading ---
  const contextValue: SavedWordsContextType = {
    savedWords,
    addWord,
    removeWord,
    isWordSaved,
    isLoading, // Provide isLoading state
  };

  return (
    <SavedWordsContext.Provider value={contextValue}>
      {children}
    </SavedWordsContext.Provider>
  );
};
```

**Step 3.3: (Optional) Handle Loading State in UI**

*   While the saved words are loading initially, you might want to show a loading indicator or prevent interaction on the "Saved" screen.
*   Modify `app/(tabs)/saved.tsx` to use the `isLoading` state from the context:

    ```typescript
    // app/(tabs)/saved.tsx
    import React from 'react';
    import { View, Text, StyleSheet, FlatList, Button, Alert, ActivityIndicator } from 'react-native'; // Add ActivityIndicator
    import { useSavedWords } from '@/context/SavedWordsContext';
    import { SavedWordType } from '@/types';

    export default function SavedScreen() {
      // Get isLoading state along with others
      const { savedWords, removeWord, isLoading } = useSavedWords();

      const handleRemovePress = (wordText: string) => { /* ... (same as before) ... */ };
      const renderItem = ({ item }: { item: SavedWordType }) => ( /* ... (same as before) ... */
         <View style={styles.savedItem}>
           <Text style={styles.savedWordText}>{item.word}</Text>
           <Button
             title="Remove"
             onPress={() => handleRemovePress(item.word)}
             color="red"
           />
         </View>
      );

      // --- NEW: Handle Loading State ---
      if (isLoading) {
        return (
          <View style={[styles.container, styles.centerContent]}>
            <ActivityIndicator size="large" />
            <Text>Loading saved words...</Text>
          </View>
        );
      }
      // --- End of Loading State Handling ---

      return (
        <View style={styles.container}>
          <Text style={styles.title}>Saved Words</Text>

          {savedWords.length === 0 ? (
            <Text style={styles.emptyText}>You haven't saved any words yet.</Text>
          ) : (
            <FlatList
              data={savedWords}
              renderItem={renderItem}
              keyExtractor={(item) => item.word}
              style={styles.list}
            />
          )}
        </View>
      );
    }

    const styles = StyleSheet.create({
      container: {
        flex: 1,
        padding: 20,
        paddingTop: 60,
      },
      // --- NEW: Style for centering loading indicator ---
      centerContent: {
        justifyContent: 'center',
        alignItems: 'center',
      },
      title: {
        fontSize: 24,
        fontWeight: 'bold',
        marginBottom: 20,
        textAlign: 'center',
      },
      emptyText: {
        textAlign: 'center',
        marginTop: 50,
        fontSize: 16,
        color: 'grey',
      },
      list: {
        flex: 1,
      },
      savedItem: {
        flexDirection: 'row',
        justifyContent: 'space-between',
        alignItems: 'center',
        paddingVertical: 15,
        borderBottomWidth: 1,
        borderBottomColor: '#eee',
      },
      savedWordText: {
        fontSize: 18,
      },
    });
    ```

**Step 3.4: Test Persistence**

1.  Run the app: `npx expo start`
2.  Go to the "Search" tab and search for a word (e.g., "hello").
3.  Save the word.
4.  Search for another word (e.g., "world").
5.  Save the second word.
6.  Go to the "Saved" tab. You should see "hello" and "world".
7.  **Close the app completely** (swipe it away from recent apps, or stop the process in the terminal and restart).
8.  **Re-open the app.**
9.  Go directly to the "Saved" tab.
10. **Verify:** You should see "hello" and "world" listed again (after a brief loading moment if you implemented Step 3.3). They were loaded from `AsyncStorage`.
11. Try removing a word, closing, and reopening to confirm removal persists.

---

**End of Phase 3**

Now the application saves the user's word list persistently across app sessions using `AsyncStorage`, managed cleanly through the React Context. This completes the core functionality outlined for the beginner version.