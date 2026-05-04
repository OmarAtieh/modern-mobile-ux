# Forms, input, IME, voice, multimodal, search

Owns: text input, IME action mapping, autofill, validation timing, multi-step flows, search and filter, voice / push-to-talk, attachments, camera-as-input, multimodal input/output. Q2 2026 currency.

## Text input — basics

Use M3 `OutlinedTextField` or `TextField`. Always specify:
- `keyboardOptions = KeyboardOptions(imeAction = …, keyboardType = …, capitalization = …)`
- `keyboardActions = KeyboardActions(onDone = { … }, onSend = { … }, onSearch = { … })`
- `singleLine` / `maxLines` per field shape
- `supportingText = { Text(errorOrHelp) }` for inline validation / help
- correct `keyboardType`: `Email` / `Number` / `Phone` / `Uri` / `Password` — picks the right keyboard layout

## IME action mapping

Pick the right action so the keyboard's bottom-right key does the right thing.

| Field | imeAction | onAction |
|---|---|---|
| Chat prompt | `ImeAction.Default` | (Send button always-visible) |
| Search input | `ImeAction.Search` | `onSearch = runQuery` |
| Form intermediate | `ImeAction.Next` | `focusManager.moveFocus(Next)` |
| Form final | `ImeAction.Done` | `focusManager.clearFocus()` |
| Multi-line note | `ImeAction.Default` | (Enter inserts newline) |
| Last field that submits | `ImeAction.Go` or `Send` | `submitForm()` |

**Chat prompt rule:** because chat is multi-line by default but Send is the most common action, use a **send button** in the prompt bar (always visible, disabled if empty) and keep `imeAction = ImeAction.Default` so Enter inserts a newline. Don't surprise users by sending on Enter.

## Autofill

For credential / OAuth / API-key fields, declare `Modifier.autofill(autofillTypes = listOf(AutofillType.Password), onFill = { ... })`. New Autofill API (Compose 1.7+). Skip for ephemeral inputs.

**Autofill scopes:** assign types correctly (`AutofillType.EmailAddress`, `AutofillType.NewUsername`, `AutofillType.NewPassword`). Wrong types prevent the credential manager from offering suggestions.

## Validation timing

**On-blur, not on-change.** Showing red errors as the user types is hostile.

```kotlin
var hasBlurred by remember { mutableStateOf(false) }
OutlinedTextField(
    value = value,
    onValueChange = onValueChange,
    isError = hasBlurred && validation(value).isError,
    supportingText = {
        if (hasBlurred && validation(value).isError) Text(validation(value).message)
    },
    modifier = Modifier.onFocusChanged { state ->
        if (!state.isFocused && value.isNotEmpty()) hasBlurred = true
    },
)
```

Exception: live validation that's *positive* feedback (password strength meter, char count).

## Inline error patterns

- Red `colorScheme.error` for field border + label.
- Supporting text: 1 line, plain language. "Email looks wrong" beats "Invalid format".
- `Modifier.semantics { error("Email looks wrong") }` — TalkBack announces.
- Reserve `supportingText` space even when empty (no layout shift).

## Multi-line auto-grow

Chat prompt grows up to ~6 lines, then scrolls inside. Set `maxLines = 6`.

## Multi-step forms

When a flow has > 4 fields or distinct phases: show segmented progress at top; one step per screen with explicit Continue/Back; save partial state per step (DataStore or ViewModel SavedStateHandle) so process death doesn't wipe progress; allow back-edit without losing forward state; final step shows a review summary before submit. Don't bury 12 fields on one scroll. Don't auto-advance.

## Search + filter

**Instant vs submit:** instant (debounced ~150ms) when index is local and cheap; submit (`ImeAction.Search`) when the query crosses network or hits a heavy index.

**Layout:** full-width `SearchBar` at top (leading magnifier, trailing clear-X when non-empty); scope/filter chips below; results render in same shape as the unfiltered list (no surprise shift). Empty results: "No matches for `<query>`" + "Clear filter" / "Search elsewhere" CTAs — never remove the search bar.

**Recent / suggested:** empty-query state shows recents + suggestions; tap fills and submits. Settings trees > 15 leaves need a search affordance.

## Voice / push-to-talk

Push-to-hold mic button using `SpeechRecognizer` (Google service-backed; offline languages on Pixel/Samsung). Use `Modifier.pointerInput { detectTapGestures(onPress = { startListening(); awaitRelease(); stopListening() }) }` on an `IconButton`; fire `haptics.gestureStart()` on press and `haptics.confirm()` on release.

**While recording:** waveform / pulsing ring on the button; replace the text field with "Listening… [transcript so far]" inline; release ends recording; transcript commits to the input (user can edit before send).

**Permissions:** request `RECORD_AUDIO` lazily on first mic-press, not at app start. Show a rationale dialog before the system prompt. Settings deep-link on "don't ask again" denial.

**On-device speech** (e.g. WhisperKit Android, whisperIME): worth the engineering investment for privacy-sensitive apps; degrade to platform `SpeechRecognizer` when on-device model is unavailable.

## Camera / photo / file attach

Replace floating icons around the prompt bar with single `+ Attach` → `ModalBottomSheet` containing Camera (`ActivityResultContracts.TakePicture`), Gallery (`PickVisualMedia`), Files (`OpenDocument`), optional cloud/Drive. Floating icons clutter the most thumb-active zone; modern AI-chat apps converged on the single-sheet pattern in 2025.

**Camera-as-input (live):** full-screen camera composable, 16:9 or 4:3 preview, capture button bottom-center, front/back swap top-right, cancel top-left, real-time analysis pill while processing.

## Multimodal output — TTS, haptics, audio cues

- **TTS:** `android.speech.tts.TextToSpeech` for read-aloud. User toggle in Settings; per-message "Speak" overflow action.
- **Haptics** as parallel feedback channel (see `interaction.md`). Never the *only* signal.
- **Audio cues** disabled by default; routed through `RingtoneManager.TYPE_NOTIFICATION` with a preference toggle.

## Battery + data costs

Voice, camera, video drain battery. When a feature has measurable cost: disclose ("Voice mode uses ~5%/hour") on first use; opt-in for heavy versions; respect `ConnectivityManager.getRestrictBackgroundStatus()` (data-saver) by defaulting to lighter codec / lower-res image / cached results when restricted.

## Anti-patterns

1. `ImeAction.Send` on a multi-line chat prompt — newlines impossible.
2. Validation on every keystroke.
3. Custom rolling-your-own STT instead of `SpeechRecognizer` (or a vetted on-device alternative).
4. Floating attachment icons around the prompt bar (use one `+` → sheet).
5. Permission requests at app start instead of point-of-use.
6. Send button that hides when empty (use disabled state — discoverability).
7. No haptic on send / mic-press / send-success.
8. Layout shift when an error appears.
9. Wrong `keyboardType` (alphabetic on a numeric field).
10. Multi-step form with no progress indicator.

## Sources

- https://developer.android.com/develop/ui/compose/text/user-input
- https://developer.android.com/references/android/speech/SpeechRecognizer
- https://github.com/argmaxinc/WhisperKitAndroid
- https://developer.android.com/training/data-storage/shared/photopicker
- https://m3.material.io/components/search/overview
- https://developer.android.com/references/android/speech/tts/TextToSpeech
