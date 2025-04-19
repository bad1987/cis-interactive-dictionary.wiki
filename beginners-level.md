**Core Functionalities for Beginners:**

1.  **Search:** Input a word, fetch its definition from the API.
2.  **Display:** Show the word, phonetic (if available), and a *simplified* view of definitions (e.g., just the first part of speech and its first definition/example).
3.  **Pronunciation:** Basic Text-to-Speech (TTS) for the word.
4.  **Save/Unsave:** Ability to save a word locally (in memory initially, then add persistence).
5.  **Saved List:** A separate screen to view and remove saved words.
6.  **Basic Navigation:** Two tabs: "Search" and "Saved".

**Simplifications:**

*   **State Management:** Start with basic `useState` within components. Then, introduce lifting state to a common ancestor (like the layout component) to share the `savedWords` list between screens. Only introduce Context API if absolutely necessary later, keeping it very simple.
*   **Persistence:** Begin with saved words only existing in memory while the app is open. Introduce `AsyncStorage` as a separate, later step to teach persistence.
*   **API Handling:** Focus on the success path. Handle basic loading states and simple error messages (e.g., "Word not found" or "Failed to fetch"). Don't worry about complex phonetic fallbacks initially.
*   **UI:** Use standard React Native components (`View`, `Text`, `TextInput`, `Button` or `TouchableOpacity`, `FlatList`). Avoid custom themed components, complex animations (like Parallax), or platform-specific UI like blur effects.
*   **Pronunciation:** Rely solely on `expo-speech` (TTS) which is simpler than handling API audio URLs and fallbacks with `expo-av`.
*   **Features Removed:** No Translation, Quiz, Word of the Day, Search History, Light/Dark mode support (stick to one theme).
*   **Language:** Use JavaScript instead of TypeScript.

**Step-by-Step Implementation Plan for Students:**

**Phase 1: Basic Search and Display**

1.  **Setup:**
    *   Create a new Expo project (JavaScript template): `npx create-expo-app simple-dictionary --template blank`
    *   Install necessary basic dependencies: `npx expo install expo-speech`
    *   Set up basic tab navigation using Expo Router:
        *   Create `app/(tabs)/index.js` (Search Screen)
        *   Create `app/(tabs)/saved.js` (Saved Words Screen)
        *   Create `app/(tabs)/_layout.js` to configure the `Tabs` navigator with two screens.
2.  **Search Screen UI (`app/(tabs)/index.js`):**
    *   Add a `TextInput` for the search term.
    *   Add a `Button` or `TouchableOpacity` to trigger the search.
    *   Add areas (`Text` components) to display the word, phonetic, and definition later.
    *   Use `useState` to manage the `searchTerm`.
3.  **API Call:**
    *   Create an `async` function (`searchWord`) inside the Search Screen component.
    *   Use `fetch` to call `https://api.dictionaryapi.dev/api/v2/entries/en/WORD`.
    *   Use `useState` for `wordData`, `isLoading`, and `error`.
    *   Implement basic `try...catch` block. Update state based on API response (success, loading, error).
4.  **Display Results:**
    *   Conditionally render:
        *   An `ActivityIndicator` when `isLoading` is true.
        *   An error message (`Text`) if `error` is set.
        *   The results if `wordData` exists.
    *   Display basic info: `wordData.word`, `wordData.phonetic` (if it exists), `wordData.meanings.partOfSpeech`, `wordData.meanings.definitions.definition`.
5.  **Pronunciation (TTS):**
    *   Add a "Speak" button.
    *   On press, call `Speech.speak(wordData.word)` using the `expo-speech` module.

**Phase 2: Saving Words (In-Memory)**

1.  **Lift State (`app/(tabs)/_layout.js`):**
    *   Introduce `useState` in the `TabLayout` component for `savedWords` (initially `[]`).
    *   Create functions `addWord` and `removeWord` within `TabLayout` that update this state (make sure `addWord` checks for duplicates).
    *   Pass `savedWords`, `addWord`, and `removeWord` down as props to the `Tabs.Screen` components using the `initialParams` option or by wrapping the `Tabs` in a custom component that provides context (simpler context approach). *Initially, prop drilling via `initialParams` might be easier for beginners to grasp.*
    *   *(Alternative for slightly more advanced beginners: Introduce a very simple `SavedWordsContext` here instead of prop drilling).*
2.  **Search Screen (`app/(tabs)/index.js`):**
    *   Receive `addWord` and `savedWords` (to check if already saved) via props (or context).
    *   Add a "Save" button.
    *   Conditionally display "Save" or "Saved" based on whether the current `wordData.word` is in the `savedWords` list.
    *   Call `addWord(wordData)` when the "Save" button is pressed.
3.  **Saved Screen (`app/(tabs)/saved.js`):**
    *   Receive `savedWords` and `removeWord` via props (or context).
    *   Use a `FlatList` to display the `savedWords`.
    *   Render each item showing the word (`item.word`).
    *   Add a "Remove" button next to each item that calls `removeWord(item.word)`.

**Phase 3: Persistence (Optional Extension)**

1.  **Install AsyncStorage:** `npx expo install @react-native-async-storage/async-storage`
2.  **Modify State Management (`app/(tabs)/_layout.js` or Context):**
    *   Import `AsyncStorage`.
    *   Use a `useEffect` hook (with an empty dependency array `[]`) to load saved words from AsyncStorage when the component mounts and update the `savedWords` state.
    *   Use another `useEffect` hook (that depends on `savedWords`) to save the current `savedWords` state to AsyncStorage whenever it changes. Handle JSON stringification/parsing.

This phased approach allows students to build the core functionality first, understand basic state management and API calls, then tackle state sharing (lifting state/simple context), and finally add persistence. It avoids overwhelming them with too many concepts simultaneously.