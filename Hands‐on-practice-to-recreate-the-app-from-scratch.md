**Hands-On Guide: Building an Interactive Dictionary App with Expo & React Native**

**Objective:** To build a functional interactive dictionary mobile app from the ground up using Expo, React Native, and Expo Router. Students will learn about core components, state management, API integration, local storage, navigation, and context.

**Prerequisites:**
*   Basic understanding of JavaScript (ES6+ features like `async/await`, arrow functions).
*   Basic understanding of React concepts (Components, Props, State).
*   Node.js and npm/yarn installed.
*   Expo Go app installed on a physical device (iOS or Android) OR an emulator/simulator set up.
*   Expo CLI installed (`npm install -g expo-cli` or use `npx expo`).

---

**Phase 1: Project Setup & Basic Navigation**

*   **Goal:** Create a new Expo project using the Expo Router template and set up the basic tab navigation structure.
*   **Concepts:** Expo CLI, Project Scaffolding, Expo Router (File-based Routing, Layout Routes), Basic React Native Components (`View`, `Text`), `StyleSheet`.

1.  **Create the Expo App:**
    *   Open your terminal and run:
        ```bash
        npx create-expo-app InteractiveDictionary --template expo-router-tabs-typescript
        cd InteractiveDictionary
        ```
    *   **Why:** `npx create-expo-app` scaffolds a new Expo project. The `--template expo-router-tabs-typescript` option gives us a starting point with TypeScript, tab navigation already set up using Expo Router, which simplifies navigation setup.

2.  **Explore the Project Structure:**
    *   Look inside the `app` directory. Notice the `(tabs)` folder and the `_layout.tsx` file inside it. This signifies a "route group" for tab navigation.
    *   The files inside `(tabs)` (`index.tsx`, `explore.tsx`) represent the screens for each tab.
    *   `app/_layout.tsx` is the root layout for the entire app.
    *   **Why:** Expo Router uses the file system to define navigation. Folders define route segments, and `_layout.tsx` files configure the layout (like Stack or Tabs) for the routes within that directory. `(folderName)` creates a group without adding `folderName` to the URL path, useful for organizing layouts.

3.  **Install Initial Dependencies:**
    *   While the template includes many, let's ensure we have what we need for later phases. Run:
        ```bash
        npx expo install expo-av expo-speech @react-native-async-storage/async-storage @react-native-picker/picker
        ```
    *   **Why:** `npx expo install` is preferred over `npm install` for Expo-specific packages as it ensures compatible versions are installed. We'll need:
        *   `expo-av`: For playing audio (pronunciations from API).
        *   `expo-speech`: For Text-to-Speech fallback.
        *   `@react-native-async-storage/async-storage`: For saving data locally (saved words, settings, history).
        *   `@react-native-picker/picker`: For the language selection dropdown in settings.

4.  **Clean Up & Rename Tabs:**
    *   Delete the file `app/(tabs)/explore.tsx`. We won't need it.
    *   Create three new empty files: `app/(tabs)/saved.tsx`, `app/(tabs)/quiz.tsx`, `app/(tabs)/settings.tsx`.
    *   Open `app/(tabs)/_layout.tsx`. This file defines the tab navigator.
    *   Modify the `<Tabs>` component:
        *   Remove the `Tabs.Screen` entry for `explore`.
        *   Add `Tabs.Screen` entries for `saved`, `quiz`, and `settings`.
        *   Update the `title` and `tabBarIcon` for each screen. You can use placeholder icons from `@expo/vector-icons` for now (like `FontAwesome`).
        *   Rename the `index` screen title to 'Search'.
    *   Your `app/(tabs)/_layout.tsx` might look something like this (simplified):

        ```typescript
        import React from 'react';
        import { Tabs } from 'expo-router';
        import FontAwesome from '@expo/vector-icons/FontAwesome'; // Example icon set

        export default function TabLayout() {
          return (
            <Tabs screenOptions={{ tabBarActiveTintColor: 'blue', headerShown: false }}>
              <Tabs.Screen
                name="index" // Corresponds to app/(tabs)/index.tsx
                options={{
                  title: 'Search',
                  tabBarIcon: ({ color }) => <FontAwesome size={28} name="search" color={color} />,
                }}
              />
              <Tabs.Screen
                name="saved" // Corresponds to app/(tabs)/saved.tsx
                options={{
                  title: 'Saved',
                  tabBarIcon: ({ color }) => <FontAwesome size={28} name="bookmark" color={color} />,
                }}
              />
              <Tabs.Screen
                name="quiz" // Corresponds to app/(tabs)/quiz.tsx
                options={{
                  title: 'Quiz',
                  tabBarIcon: ({ color }) => <FontAwesome size={28} name="question-circle" color={color} />,
                }}
              />
              <Tabs.Screen
                name="settings" // Corresponds to app/(tabs)/settings.tsx
                options={{
                  title: 'Settings',
                  tabBarIcon: ({ color }) => <FontAwesome size={28} name="cog" color={color} />,
                }}
              />
            </Tabs>
          );
        }
        ```

5.  **Add Basic Content to Screens:**
    *   In each of the new files (`saved.tsx`, `quiz.tsx`, `settings.tsx`), add a basic component:

        ```typescript
        // Example for saved.tsx (adapt for others)
        import React from 'react';
        import { View, Text, StyleSheet } from 'react-native';

        export default function SavedScreen() {
          return (
            <View style={styles.container}>
              <Text style={styles.title}>Saved Words</Text>
              {/* Content will go here */}
            </View>
          );
        }

        const styles = StyleSheet.create({
          container: {
            flex: 1,
            justifyContent: 'center',
            alignItems: 'center',
          },
          title: {
            fontSize: 20,
            fontWeight: 'bold',
          },
        });
        ```
    *   Do the same for `quiz.tsx` and `settings.tsx`, changing the title text.
    *   Modify `app/(tabs)/index.tsx` similarly for the Search screen.

6.  **Run the App:**
    *   Start the development server:
        ```bash
        npx expo start
        ```
    *   Open the app in the Expo Go app on your device or in an emulator/simulator.
    *   **Verify:** You should see a tab bar at the bottom with four tabs: Search, Saved, Quiz, and Settings. Tapping each tab should navigate to the corresponding basic screen you created.

---

**Phase 2: Core Search Functionality (Search Screen)**

*   **Goal:** Implement the word search input, API call to the dictionary, and display the results on the Search screen (`app/(tabs)/index.tsx`).
*   **Concepts:** `TextInput`, `TouchableOpacity`, `ScrollView`, `ActivityIndicator`, State Management (`useState`), API Integration (`fetch`, `async/await`), Conditional Rendering, Mapping Data.

1.  **Set up the Search UI (`app/(tabs)/index.tsx`):**
    *   Import necessary components: `useState` from `react`, and `TextInput`, `TouchableOpacity`, `ScrollView`, `ActivityIndicator`, `StyleSheet` from `react-native`.
    *   Replace the basic `View`/`Text` with:
        *   A `View` container.
        *   A `TextInput` for entering the search term.
        *   A `TouchableOpacity` acting as a search button.
        *   A `ScrollView` to display results (important for long definitions).
        *   An `ActivityIndicator` for loading state.
    *   Add basic styles using `StyleSheet.create`.

2.  **Manage State:**
    *   Inside the `SearchScreen` component, add state variables using `useState`:
        ```typescript
        const [searchTerm, setSearchTerm] = useState('');
        const [wordData, setWordData] = useState<any>(null); // Use 'any' for now, refine later
        const [isLoading, setIsLoading] = useState(false);
        const [error, setError] = useState<string | null>(null);
        ```
    *   **Why:**
        *   `searchTerm`: To hold the text entered by the user.
        *   `wordData`: To store the definition data fetched from the API.
        *   `isLoading`: To show a loading indicator during the API call.
        *   `error`: To display error messages if the API call fails.

3.  **Handle Input:**
    *   Link the `TextInput`'s `value` prop to `searchTerm`.
    *   Use the `onChangeText` prop to update `searchTerm` state: `onChangeText={setSearchTerm}`.
    *   Add an `onPress` handler to the search `TouchableOpacity` that will call the API function (we'll create this next).

4.  **Fetch Data from API:**
    *   Create an `async` function `searchWord` inside the component:
        ```typescript
        const searchWord = async () => {
          if (!searchTerm.trim()) return; // Don't search if input is empty

          setIsLoading(true);
          setError(null);
          setWordData(null); // Clear previous results

          try {
            // Use the actual API endpoint from the documentation
            const response = await fetch(`https://api.dictionaryapi.dev/api/v2/entries/en/${searchTerm.trim()}`);

            if (!response.ok) {
              if (response.status === 404) {
                throw new Error(`No definitions found for "${searchTerm}"`);
              }
              throw new Error('Failed to fetch definition. Status: ' + response.status);
            }

            const data = await response.json();
            console.log('API Response:', JSON.stringify(data, null, 2)); // Log to inspect

            if (data && data.length > 0) {
              // Basic phonetic handling (like in original code)
              const result = data[0];
              if (!result.phonetic && result.phonetics && result.phonetics.length > 0) {
                 const phoneticText = result.phonetics.find((p: any) => p.text)?.text;
                 if (phoneticText) {
                   result.phonetic = phoneticText;
                 }
              }
              setWordData(result);
            } else {
              // Handle cases where the API returns an empty array or unexpected structure
              throw new Error('No definition data found in the response.');
            }
          } catch (err: any) { // Catch any type of error
             console.error("API Error:", err);
             setError(err instanceof Error ? err.message : 'An unknown error occurred');
          } finally {
            setIsLoading(false); // Ensure loading stops even if there's an error
          }
        };
        ```
    *   Call `searchWord` from the search button's `onPress`.
    *   Add `onSubmitEditing={searchWord}` to the `TextInput` to allow searching via the keyboard's return key.
    *   **Why:** `async/await` makes handling asynchronous operations (like network requests) cleaner. `try...catch...finally` ensures proper error handling and state updates. We clear previous results (`setWordData(null)`) before starting a new search. Logging the response helps debug API issues.

5.  **Display Results:**
    *   Below the search input/button, use conditional rendering:
        *   If `isLoading` is true, show `<ActivityIndicator size="large" />`.
        *   If `error` is not null, show the error message using `<Text style={styles.errorText}>{error}</Text>`.
        *   If `wordData` is not null (and not loading/error), display the data:
            *   Use a `ScrollView` to contain the results.
            *   Display `wordData.word` and `wordData.phonetic`.
            *   Map through `wordData.meanings`:
                *   For each `meaning`, display `meaning.partOfSpeech`.
                *   Map through `meaning.definitions`:
                    *   Display the `definition.definition`.
                    *   Conditionally display `definition.example` if it exists.
    *   Use `<Text>` components for all text display. Apply styles as needed.
    *   **Why:** Conditional rendering ensures the UI shows the correct state (loading, error, or data). `ScrollView` allows users to see all content if it exceeds the screen height. Mapping is essential for displaying lists of data like meanings and definitions.

6.  **Refine Data Structure (Optional but Recommended):**
    *   Create an interface `DictionaryWord` (e.g., in a `types.ts` file or directly in `index.tsx`) based on the API response structure you observed in the console log.
    *   Update the `wordData` state: `useState<DictionaryWord | null>(null)`.
    *   Update the API fetch logic to handle the structure correctly and potentially provide fallbacks (like the phonetic handling). This improves type safety and code clarity.

7.  **Test:** Run the app, type a word (e.g., "hello"), and press search. Verify that the loading indicator shows, then the definition appears, or an error message if the word isn't found or the API fails.

---

**Phase 3: Pronunciation & Initial Saving (Search Screen)**

*   **Goal:** Add buttons to play audio pronunciation (API or TTS) and save the currently displayed word (using local state for now).
*   **Concepts:** `expo-av` (Audio Playback), `expo-speech` (Text-to-Speech), Event Handlers, Local State Limitations.

1.  **Add Pronunciation Button (`app/(tabs)/index.tsx`):**
    *   Inside the results display section (where `wordData` is shown), add a `TouchableOpacity` with a speaker icon next to the word/phonetic.
    *   Add an `onPress` handler to this button, e.g., `onPress={speakWord}`.

2.  **Implement Pronunciation Logic:**
    *   Create the `speakWord` function:
        ```typescript
        const speakWord = async () => { // Make async if using expo-av
          if (!wordData) return;

          // Find an audio URL first
          const audioEntry = wordData.phonetics?.find((p: any) => p.audio && p.audio.length > 0);
          const audioUrl = audioEntry?.audio;

          if (audioUrl) {
            console.log('Playing audio from URL:', audioUrl);
            try {
              // Need to create and play sound
              const { sound } = await Audio.Sound.createAsync(
                 { uri: audioUrl },
                 { shouldPlay: true } // Play immediately
              );
              // Optional: Unload sound after playing - requires managing the sound object state
              // sound.setOnPlaybackStatusUpdate(async (status) => {
              //   if (status.isLoaded && status.didJustFinish) {
              //     await sound.unloadAsync();
              //     console.log('Audio unloaded');
              //   }
              // });
            } catch (err) {
              console.error('Failed to play audio from URL:', err);
              // Fallback to TTS if audio playback fails
              console.log('Falling back to TTS for:', wordData.word);
              Speech.speak(wordData.word);
            }
          } else {
            // Fallback to TTS if no audio URL is available
            console.log('No audio URL found, using TTS for:', wordData.word);
            Speech.speak(wordData.word);
          }
        };
        ```
    *   Import `Audio` from `expo-av` and `Speech` from `expo-speech`.
    *   **Why:** We prioritize playing audio directly from the API if available (`expo-av`). If not, or if playback fails, we use the device's Text-to-Speech engine (`expo-speech`) as a fallback. `Audio.Sound.createAsync` loads the sound, and `{ shouldPlay: true }` starts it immediately. Error handling is crucial for network/playback issues.

3.  **Add Save Button (Temporary Local State):**
    *   Add another `TouchableOpacity` with a bookmark icon in the results section.
    *   Add *local* state *within* `SearchScreen` for now:
        ```typescript
        const [tempSavedWords, setTempSavedWords] = useState<DictionaryWord[]>([]);
        ```
    *   Create a `saveWord` function:
        ```typescript
        const saveWord = () => {
          if (!wordData) return;

          // Check if already saved (using the temporary local state)
          const isAlreadySaved = tempSavedWords.some(
            (w) => w.word.toLowerCase() === wordData.word.toLowerCase()
          );

          if (!isAlreadySaved) {
            setTempSavedWords((prevWords) => [...prevWords, wordData]);
            console.log('Saved locally (temp):', wordData.word);
            // Later: Add visual feedback e.g., Alert.alert('Saved!');
          } else {
            console.log('Already saved (temp):', wordData.word);
            // Later: Implement unsave or provide feedback
          }
        };
        ```
    *   Call `saveWord` from the bookmark button's `onPress`.
    *   **Why:** This introduces the saving concept. We use local state *temporarily* to demonstrate the action. We check for duplicates before adding. This state *will not* persist or be available on other screens yet – that's the next phase's problem to solve.

4.  **Test:** Search for a word. Tap the speaker icon – you should hear the pronunciation (either from an audio file or TTS). Tap the bookmark icon – check your console logs to see the word being added to the `tempSavedWords` array. Notice that if you search for another word and save it, the previous word is still in the *local* state for *this screen instance*, but it won't be there if you navigate away and back (or reload the app).

---

**Phase 4: Shared State (Context) & Saved Words Screen**

*   **Goal:** Implement shared state using React Context to manage saved words across the Search and Saved screens, and persist the saved words using AsyncStorage.
*   **Concepts:** React Context API (`createContext`, `useContext`, Provider), Custom Hooks, State Lifting, `AsyncStorage`, `useEffect`, `FlatList`.

1.  **Explain the Problem:** The `tempSavedWords` state in `SearchScreen` is local. The `SavedScreen` needs access to this list, and the list needs to persist even when the app closes.
2.  **Create the Context:**
    *   Create a new folder `context` in your project root.
    *   Create `context/SavedWordsContext.tsx`.
    *   Define the `DictionaryWord` interface (if not already done globally).
    *   Set up the context structure (referencing the original app's `SavedWordsContext.tsx`):
        ```typescript
        import React, { createContext, useContext, useState, useEffect, ReactNode } from 'react';
        import AsyncStorage from '@react-native-async-storage/async-storage';

        // Define the type for a dictionary word (use your existing interface)
        export interface DictionaryWord {
          word: string;
          phonetic?: string;
          meanings: {
            partOfSpeech: string;
            definitions: {
              definition: string;
              example?: string;
            }[];
          }[];
          phonetics?: {
            text?: string;
            audio?: string;
          }[];
        }

        // Define the context type
        interface SavedWordsContextType {
          savedWords: DictionaryWord[];
          isLoading: boolean; // To track loading from storage
          addWord: (word: DictionaryWord) => void;
          removeWord: (word: string) => void;
          isWordSaved: (word: string) => boolean;
        }

        // Create the context with a default value
        const SavedWordsContext = createContext<SavedWordsContextType>({
          savedWords: [],
          isLoading: true,
          addWord: () => console.warn('addWord function not ready'),
          removeWord: () => console.warn('removeWord function not ready'),
          isWordSaved: () => false,
        });

        // Create a custom hook to use the context easily
        export const useSavedWords = () => useContext(SavedWordsContext);

        // Create the provider component
        export function SavedWordsProvider({ children }: { children: ReactNode }) {
          const [savedWords, setSavedWords] = useState<DictionaryWord[]>([]);
          const [isLoading, setIsLoading] = useState(true); // Start as true

          // --- Persistence Logic ---
          // Load saved words from AsyncStorage on component mount
          useEffect(() => {
            const loadSavedWords = async () => {
              setIsLoading(true); // Ensure loading state is true initially
              try {
                const savedWordsJson = await AsyncStorage.getItem('savedWords');
                if (savedWordsJson) {
                  setSavedWords(JSON.parse(savedWordsJson));
                }
              } catch (error) {
                console.error('Failed to load saved words:', error);
              } finally {
                setIsLoading(false); // Loading finished
              }
            };
            loadSavedWords();
          }, []); // Empty dependency array means run once on mount

          // Save words to AsyncStorage whenever savedWords changes (and not loading)
          useEffect(() => {
            const saveToPersistentStorage = async () => {
              try {
                await AsyncStorage.setItem('savedWords', JSON.stringify(savedWords));
                console.log('Words saved to AsyncStorage');
              } catch (error) {
                console.error('Failed to save words:', error);
              }
            };

            // Only save after initial loading is complete
            if (!isLoading) {
              saveToPersistentStorage();
            }
          }, [savedWords, isLoading]); // Run when savedWords or isLoading changes

          // --- Context Functions ---
          const addWord = (wordToAdd: DictionaryWord) => {
            setSavedWords((prevWords) => {
              // Check if word already exists (case-insensitive)
              if (prevWords.some((w) => w.word.toLowerCase() === wordToAdd.word.toLowerCase())) {
                console.log(`"${wordToAdd.word}" is already saved.`);
                return prevWords; // Return previous state if already exists
              }
              console.log(`Adding "${wordToAdd.word}" to saved words.`);
              return [...prevWords, wordToAdd]; // Add the new word
            });
          };

          const removeWord = (wordToRemove: string) => {
            setSavedWords((prevWords) => {
              const updatedWords = prevWords.filter(
                (word) => word.word.toLowerCase() !== wordToRemove.toLowerCase()
              );
              if (updatedWords.length < prevWords.length) {
                 console.log(`Removing "${wordToRemove}" from saved words.`);
              }
              return updatedWords;
            });
          };

          const isWordSaved = (wordToCheck: string): boolean => {
            return savedWords.some(
              (word) => word.word.toLowerCase() === wordToCheck.toLowerCase()
            );
          };

          // Provide the state and functions to children
          const contextValue = {
            savedWords,
            isLoading,
            addWord,
            removeWord,
            isWordSaved,
          };

          return (
            <SavedWordsContext.Provider value={contextValue}>
              {children}
            </SavedWordsContext.Provider>
          );
        }
        ```
    *   **Why:** Context provides a way to pass data through the component tree without having to pass props down manually at every level. The Provider component holds the state and logic. The custom hook (`useSavedWords`) makes consuming the context cleaner in components. `AsyncStorage` provides simple key-value persistence. `useEffect` is used to load data when the provider mounts and save data whenever the `savedWords` state changes.

3.  **Wrap the App with the Provider:**
    *   Open `app/(tabs)/_layout.tsx`.
    *   Import `SavedWordsProvider` from your context file.
    *   Wrap the `<Tabs>` component with `<SavedWordsProvider>`:
        ```typescript
        // app/(tabs)/_layout.tsx
        import { SavedWordsProvider } from '@/context/SavedWordsContext'; // Adjust path if needed
        // ... other imports

        export default function TabLayout() {
          return (
            <SavedWordsProvider> {/* Provider wraps Tabs */}
              <Tabs /* ... screenOptions ... */ >
                {/* ... Tabs.Screen components ... */}
              </Tabs>
            </SavedWordsProvider>
          );
        }
        ```
    *   **Why:** This makes the `savedWords` state and the `addWord`/`removeWord`/`isWordSaved` functions available to all screens defined within the `<Tabs>` navigator.

4.  **Refactor Search Screen (`app/(tabs)/index.tsx`):**
    *   Remove the temporary `tempSavedWords` state and its related logic.
    *   Import `useSavedWords` from your context file.
    *   Get the necessary functions/state from the context:
        ```typescript
        const { addWord, isWordSaved } = useSavedWords();
        ```
    *   Update the `saveWord` function to use the context's `addWord`:
        ```typescript
        const saveWord = () => {
          if (wordData) {
            addWord(wordData); // Use context function
            // Maybe add visual feedback like Alert.alert('Word Saved!');
          }
        };
        ```
    *   Update the bookmark button to show a different state if the word is already saved. Use the `isWordSaved` function:
        ```typescript
        // Inside the results view where wordData is displayed
        {wordData && (
          // ... other word details ...
          <TouchableOpacity onPress={saveWord} disabled={isWordSaved(wordData.word)}>
            <FontAwesome
              name={isWordSaved(wordData.word) ? "bookmark" : "bookmark-o"} // Filled vs outline icon
              size={24}
              color={isWordSaved(wordData.word) ? "green" : "grey"} // Different color/style
            />
          </TouchableOpacity>
        )}
        ```

5.  **Implement Saved Words Screen (`app/(tabs)/saved.tsx`):**
    *   Import `React`, `FlatList`, `View`, `Text`, `TouchableOpacity`, `StyleSheet` from `react-native`.
    *   Import `useSavedWords` and `DictionaryWord` from your context.
    *   Import an icon component (e.g., `FontAwesome`).
    *   Get the saved words and remove function from context:
        ```typescript
        const { savedWords, removeWord, isLoading } = useSavedWords();
        ```
    *   Use `FlatList` to display the `savedWords`:
        ```typescript
        import React from 'react';
        import { View, Text, StyleSheet, FlatList, TouchableOpacity, ActivityIndicator, Alert } from 'react-native';
        import { useSavedWords, DictionaryWord } from '@/context/SavedWordsContext'; // Adjust path
        import FontAwesome from '@expo/vector-icons/FontAwesome'; // Example icon set

        export default function SavedScreen() {
          const { savedWords, removeWord, isLoading } = useSavedWords();

          const handleRemovePress = (word: string) => {
            Alert.alert(
              'Remove Word',
              `Are you sure you want to remove "${word}"?`,
              [
                { text: 'Cancel', style: 'cancel' },
                { text: 'Remove', style: 'destructive', onPress: () => removeWord(word) },
              ]
            );
          };

          const renderItem = ({ item }: { item: DictionaryWord }) => (
            <View style={styles.wordItem}>
              <View style={styles.wordInfo}>
                 <Text style={styles.wordText}>{item.word}</Text>
                 {item.phonetic && <Text style={styles.phoneticText}>{item.phonetic}</Text>}
                 {/* Optionally show first definition */}
                 {item.meanings[0]?.definitions[0]?.definition && (
                    <Text style={styles.definitionText} numberOfLines={2}>
                       {item.meanings[0].definitions[0].definition}
                    </Text>
                 )}
              </View>
              <TouchableOpacity onPress={() => handleRemovePress(item.word)} style={styles.removeButton}>
                <FontAwesome name="trash" size={24} color="red" />
              </TouchableOpacity>
            </View>
          );

          if (isLoading) {
            return (
              <View style={[styles.container, styles.center]}>
                <ActivityIndicator size="large" />
              </View>
            );
          }

          if (savedWords.length === 0) {
            return (
              <View style={[styles.container, styles.center]}>
                <Text style={styles.emptyText}>No words saved yet.</Text>
                <Text style={styles.emptyText}>Use the Search tab to find and save words.</Text>
              </View>
            );
          }

          return (
            <View style={styles.container}>
               <Text style={styles.title}>Saved Words ({savedWords.length})</Text>
              <FlatList
                data={savedWords}
                renderItem={renderItem}
                keyExtractor={(item) => item.word} // Use word as the key
                contentContainerStyle={styles.list}
              />
            </View>
          );
        }

        const styles = StyleSheet.create({
          container: {
            flex: 1,
            paddingTop: 50, // Adjust as needed for status bar/header
            paddingHorizontal: 16,
          },
          center: {
             justifyContent: 'center',
             alignItems: 'center',
          },
          title: {
            fontSize: 24,
            fontWeight: 'bold',
            marginBottom: 20,
            textAlign: 'center',
          },
          list: {
            paddingBottom: 20,
          },
          wordItem: {
            backgroundColor: '#f9f9f9', // Example style
            padding: 15,
            marginBottom: 10,
            borderRadius: 8,
            flexDirection: 'row',
            justifyContent: 'space-between',
            alignItems: 'center',
            borderWidth: 1,
            borderColor: '#eee',
          },
          wordInfo: {
             flex: 1, // Take available space
             marginRight: 10,
          },
          wordText: {
            fontSize: 18,
            fontWeight: 'bold',
          },
          phoneticText: {
            fontSize: 14,
            color: '#555',
            marginTop: 2,
          },
          definitionText: {
             fontSize: 14,
             color: '#777',
             marginTop: 4,
          },
          removeButton: {
             padding: 8, // Easier to tap
          },
          emptyText: {
             fontSize: 16,
             color: '#888',
             textAlign: 'center',
             marginBottom: 5,
          }
        });
        ```
    *   Add an `Alert` confirmation before removing a word.
    *   Handle the loading state and the case where no words are saved.
    *   **Why:** `FlatList` is efficient for displaying potentially long lists. `keyExtractor` is crucial for React Native to manage list items effectively. We use the context's `removeWord` function to modify the shared state.

6.  **Test:**
    *   Save a few words from the Search screen. Check the console logs for confirmation from the context provider.
    *   Navigate to the Saved screen. You should see the words you saved.
    *   Remove a word from the Saved screen. It should disappear from the list.
    *   Navigate back to the Search screen. Search for the removed word – the bookmark icon should now be in the "unsaved" state.
    *   Close and reopen the app (or reload it). Navigate to the Saved screen – the words should still be there (loaded from AsyncStorage).

---

**(Continue with Phases 5-10 in a similar manner):**

*   **Phase 5: Word of the Day:** Create `WordOfDayContext`, implement fetching/storage logic, display on `index.tsx`.
*   **Phase 6: Vocabulary Quiz:** Implement `quiz.tsx`, use `useSavedWords`, generate questions, manage quiz state.
*   **Phase 7: Translation & Settings:** Create `LanguageContext`, implement `settings.tsx` with `Switch`/`Picker`, integrate translation calls into `index.tsx`/`saved.tsx`.
*   **Phase 8: Search History:** Create `HistoryContext`, integrate logging in `index.tsx`, add management in `settings.tsx`, display suggestions in `index.tsx`.
*   **Phase 9: Styling & Polish:** Introduce `ThemedText`/`ThemedView`, `useColorScheme`, `constants/Colors`, `IconSymbol` component, refine `StyleSheet`s.
*   **Phase 10: Further Exploration:** Discuss accessibility, performance, etc.

---

This detailed, phased approach allows students to build complexity incrementally, understand the *why* behind each step (especially the transition from local state to Context), and see the app evolve. Remember to encourage them to refer to the original app's code snippets provided in the documentation when implementing specific functions like API calls or context logic.