---
name: "skill-coding-in-react-native-expo"
description: Best practices and rules for coding in React Native Expo projects, specifically using Expo Router.
---

# Coding in React Native (Expo)

Follow these rules and best practices when working on React Native projects with Expo and Expo Router.

## Mandatory UI Design Rule (Always Apply)

*   **Refactoring UI is MANDATORY for ALL UI Work**: Every UI creation, edit, or refactoring **MUST** strictly adhere to the principles of the *Refactoring UI* book. Do not just make things "work"—make them look professional, premium, and visually balanced.
    *   **Visual Hierarchy**: Use font weight (Medium/Bold), color (Grays vs. Primary), and contrast to differentiate importance. Never rely on font size alone.
    *   **Tactical Spacing**: Use generous white space. Prefer consistent `padding` and `gap`. Avoid crowded layouts.
    *   **Functional Color**: Use curated palettes. Use soft grays for secondary text instead of pure black. Follow the project's border/shadow convention.
    *   **Typography**: Use high-quality fonts. Use `letterSpacing` and `lineHeight` to improve readability.
    *   **Consistency**: Stick to a strict scale for spacing, font sizes, and border-radii (e.g., multiples of 4 or 8).
    *   **Micro-interactions**: Use subtle press effects and smooth transitions to make the UI feel "alive" and responsive.
    *   **No Placeholders**: Never use generic placeholders. Use realistic data and professional imagery (or generate them).

## Project Structure & Routing (Expo Router)

*   **File-Based Routing**: Use the `app/` directory. Files in `app/` become routes.
    *   `index.tsx` -> `/`
    *   `settings.tsx` -> `/settings`
    *   `(tabs)/_layout.tsx` -> Layout for a tab group.
    *   `[id].tsx` -> Dynamic route (e.g., `/user/123`).
*   **Layouts**: Use `_layout.tsx` to define navigation structure (Stack, Tabs, Drawer) and wrap screens.
    *   Example: `export default function Layout() { return <Stack />; }`
*   **Link**: Use `<Link href="/path" asChild>` from `expo-router` for navigation.
*   **Native Directories**: **DO NOT EDIT** `android` and `ios` folders. They are recreated every time a build is created.

## Components & Styling

*   **Core Components**: Use `View`, `Text`, `Image`, `TouchableOpacity` from `react-native`. **Do not use HTML tags** (`div`, `p`, `img`).
*   **Reusability**: Break UI into small, focused components. If a component is used in **2 or more files**, move it to a shared `src/components/` directory and import it.
*   **Styling**:
    *   **NativeWind (Tailwind)**: If configured, use `className` props.
    *   **StyleSheet**: Otherwise, use `StyleSheet.create`. Avoid inline styles for performance.
*   **Responsive**: Use `useWindowDimensions` for responsive logic if needed, but prefer flexible layouts (Flexbox).
*   **SafeArea**: Use `SafeAreaView` from `react-native-safe-area-context` to handle notches and navigation bars properly.
*   **TextInput**: When using a `placeholder`, always explicitly provide `placeholderTextColor` to ensure consistent behavior and appearance across Android and iOS.

## UI/UX Best Practices

*   **Platform Specifics**: Use `Platform.OS` or `.ios.tsx` / `.android.tsx` extensions for platform-specific variations.
*   **Gestures**: Use `react-native-gesture-handler` for advanced gestures.
*   **Swiping**: Use the `react-native-pager-view` package for gesture-based swiping.
*   **Images**: Use `expo-image` for optimized image loading.
*   **Skeleton Loaders**: **Compulsory for Data Loading**. When loading data, always show skeleton loading with shimmers effect, do not show spinner.
    *   **Creation**: If a page lacks a skeleton loader, create one that mirrors the page's layout.
    *   **Sync Maintenance**: When updating a page's UI, simultaneously update its skeleton loader to maintain visual consistency.
*   **Modals (Default Behavior)**:
    *   **Appearance**: Modals must open from the bottom (bottom-sheet style).
    *   **Max Height**: Modals should have a `maxHeight` of **90%** of the screen height.
    *   **Keyboard Handling**: Modals must be wrapped in a `KeyboardAvoidingView` so that when the keyboard opens, the modal moves up and is not hidden behind the keyboard.
    *   **Dismissal**: Modals **MUST** close when the user clicks outside of the modal area.
*   **Keyboard Avoiding**: Screens or modals with text inputs must use `KeyboardAvoidingView` so inputs are not hidden by the keyboard.
    *   **Layout**: Typical stack is `SafeAreaView` → `KeyboardAvoidingView` → `ScrollView` / form content.
    *   **Behavior**: Use platform-appropriate `behavior` — commonly `padding` on iOS; on Android `undefined`.
    *   **Offset**: Set `keyboardVerticalOffset` when a header, tab bar, or custom nav is present.
    *   **Reusability**: If keyboard behavior logic is repeated across screens, extract it into a shared hook in `src/hooks/`.

## State & Logic

*   **Hooks**: Use Functional Components with Hooks (`useState`, `useEffect`, `useCallback`).
*   **Async Storage**: Use logic inside `useEffect` or event handlers.
*   **Custom Hooks**: Extract reusable logic into distinct hook files (e.g., `src/hooks/useAuth.ts`).
*   **State Management**: If a state variable is used in **2 or more files**, create a Context (`createContext`) to manage it. Always create a custom hook (e.g., `useMyContext`) to consume the context easily. Avoid excessive prop drilling.
    *   **API Integration**: If context state relies on an API response, **make the API call inside the Context**. Expose the state so all consuming files are updated simultaneously with fresh data.
*   **Component Structure**: strict order inside components:
    1.  State declarations & Hooks
    2.  Helper functions & Event handlers
    3.  `useEffect` **with** dependencies
    4.  `useEffect` **without** dependencies
    5.  `return` (UI JSX)

## Performance

*   **Lists**: ALWAYS use `FlashList` from `@shopify/flash-list` for lists. Never `map` inside a `ScrollView`.
    *   **Install**: `npx expo install @shopify/flash-list` if the project doesn't have it yet (v2 requires the New Architecture).
    *   **Project override**: If the project's rules (`AGENTS.md` / `CLAUDE.md` / `docs/ai-rules/ui.md`) name a different list component (e.g. `FlatList`), follow the project.
*   **Memoization**: Use `React.memo`, `useMemo`, and `useCallback` to prevent unnecessary re-renders.

## Expo APIs

*   **Installation**: Use `npx expo install package-name` to ensure version compatibility.
*   **Permissions**: Handle permissions properly using Expo's permission hooks (e.g., `useCameraPermissions`).
*   **Fonts**: Load fonts in the root layout using `useFonts`.

## API & Data Fetching

*   **Centralization**: All API calls must be made from the `src/services/api/` directory.
*   **Organization**: Group endpoints by feature (e.g., `src/services/api/profile.ts`).
*   **Separation**: Do not invoke `fetch` or `axios` directly in UI components; import functions from the services.
*   **Priority**: **Prefer making API calls in a Context** if the data is even slightly likely to be shared. Only make calls in individual files if the data is strictly local and ephemeral.
*   **Null Safety**: ALWAYS handle cases where API response data is `null` or empty in UI components. Show loading states or empty placeholders; never assume data exists.

## Naming Conventions

*   **Files**:
    *   **Screens/Routes (`app/`)**: `kebab-case` (e.g., `src/app/handover-to-rider.tsx`).
    *   **Components**: `PascalCase` (e.g., `src/components/UserProfile.tsx`).
    *   **Hooks**: `camelCase`, prefixed with `use` (e.g., `src/hooks/useAuth.ts`).
    *   **Utilities/Services**: `camelCase` (e.g., `src/services/apiService.ts`, `src/utils/dateUtils.ts`).
*   **Code**:
    *   **Component Names**: `PascalCase` (e.g., `function UserProfile() {}`).
    *   **Variables/Functions**: `camelCase` (e.g., `updatedUser`, `fetchData()`).
    *   **Constants**: `UPPER_SNAKE_CASE` for global constants (e.g., `API_URL`).
    *   **Types/Interfaces**: `PascalCase` (e.g., `UserData`, `AuthResponse`). Prefer `type` for object shapes, unions, and generics; use `interface` only when needed (e.g., declaration merging or extending library types).

## Code Quality & Principles

*   **Minimalism**: Always code with the minimum amount of code that will make the feature working or resolve the bug, do not make the code bulky.
*   **Logging**: When logging objects, always use `JSON.stringify(object, null, 2)` to print them in a readable, formatted way.
*   **DRY (Don't Repeat Yourself)**:
    *   **Logic**: If you copy-paste logic 2+ times, extract it into a utility function or custom hook.
    *   **UI**: If you copy-paste JSX 2+ times, extract it into a reusable component.
    *   **Constants**: Hardcoded strings/numbers used multiple times must be moved to a constants file.
    *   **Utility Functions**: If a function in a file is a utility function (pure logic, no UI, reusable), generalize its name and parameters, create it in the `src/utils/` folder (e.g., `src/utils/dateUtils.ts`, `src/utils/stringUtils.ts`), and import it where needed.

## Screen completion checklist

Before marking a screen done, verify every applicable item below:

*   **Safe area** — `SafeAreaView` (or parent layout already provides it).
*   **Skeleton loading** — shimmer placeholder on initial fetch.
*   **Pull to refresh** — `refreshControl` on screens/modals that fetch data.
*   **Keyboard avoiding** — `KeyboardAvoidingView` on forms with text inputs.
*   **Empty & error states** — handle `null`, empty, and failed API responses.
*   **Lists** — `FlashList` (or the project's named list component) for long or growing lists.
*   **Project overrides** — follow repo-specific rules (e.g. `.cursor/rules/`) when they exist.

## Common Pitfalls to Avoid

*   ❌ Don't use `window` or `document` objects (unless inside a web-only check).
*   ❌ Don't default to hardcoded pixel values for layout; use Flexbox.
*   ❌ Don't leave `console.log` in production code.
