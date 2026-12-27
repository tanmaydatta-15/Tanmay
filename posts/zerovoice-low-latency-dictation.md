# Designing Zerovoice for Fast, Low-Clutter Dictation

Voice typing on Android often feels heavier than it should. **Zerovoice** started as an experiment to strip dictation back to essentials: tap, speak, insert text, done.

## Core design rules

1. **Immediate listening state** — the microphone button starts capturing on the first tap without extra screens.
2. **Clear visual feedback** — a lightweight waveform reflects active capture without distracting animations.
3. **Open source by default** — keep the codebase readable so others can inspect permissions and extend language packs.

## Handling interruptions cleanly

Android audio focus can be interrupted by calls, timers, or Bluetooth switches. Instead of holding a stale session, Zerovoice releases the recognizer immediately and surfaces the partial transcript:

```kotlin
fun onAudioFocusLost(partialText: String, onFlush: (String) -> Unit) {
    val clean = partialText.trim()
    if (clean.isNotEmpty()) {
        onFlush(clean)
    }
}
```

## What comes next

The next milestone focuses on improving punctuation shortcuts and keeping idle battery draw close to zero on older devices.
