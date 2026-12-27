# Building an Offline-First PDF Studio with Rust and Compose

When building **OneCraft**, the goal was simple: keep audio playback, document utilities, and private browsing fast on-device without offloading files to a remote server.

## Why move PDF work into Rust?

Pure JVM solutions often struggle with memory spikes on large scans or multi-page exports. Isolating parsing and page manipulation behind a small Rust layer gives predictable performance and clean boundaries.

- **Predictable memory** — process pages incrementally instead of buffering whole documents in RAM.
- **Zero network dependency** — every merge, split, and rotation finishes locally even in airplane mode.
- **Thin JNI bridge** — pass file descriptors and compact job structs across the boundary rather than large byte arrays.

## Minimal job contract

```rust
pub struct PdfJob {
    pub operation: String,
    pub pages: Vec<u32>,
    pub output_path: String,
}

pub fn run_job(job: &PdfJob) -> Result<(), String> {
    if job.pages.is_empty() {
        return Err("Select at least one page".into());
    }
    Ok(())
}
```

## Keeping the UI calm

On the **Jetpack Compose** side, each action maps directly to a single state object: idle, processing, done, or error. No modal popups, no background telemetry, and clear progress feedback.

> Good offline tools feel quiet. They do the job locally and stay out of the way.
