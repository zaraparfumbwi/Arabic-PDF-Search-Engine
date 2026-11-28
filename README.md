# Arabic PDF Search Engine

A native Android application for managing and searching Arabic text in PDF books, with an emphasis on preserving source integrity.

## Project status

- Current phase: Milestone 0 — project foundation and technology validation.
- Platform: Android.
- Application ID: `com.arabicpdfsearch.engine`.
- Roadmap: follow the ten milestones (M0–M9) defined in the project's SRS v1.0.

## Core principle

**Preserve First, Search Second, AI Assists Only.**

1. Original PDF files are treated as read-only source material.
2. Raw OCR output is retained separately and is never overwritten by normalization or corrections.
3. Normalized text and search indexes are stored separately from raw OCR.
4. AI may flag uncertainty and suggest corrections in a separate layer. It must not invent, reconstruct, complete, or overwrite source text.
5. Search results are navigation aids; they do not replace verification against the source PDF.

## Planned technical foundation

- Kotlin and Jetpack Compose
- MVVM with Clean Architecture
- Room / SQLite, with FTS5 subject to Arabic tokenizer validation
- Android Storage Access Framework (SAF) for user-selected Internal Storage or SD Card locations
- WorkManager for durable background processing
- Hilt for dependency injection
- DataStore for application preferences

The implementation will be introduced incrementally. Planned feature directories do not mean those features are already implemented.

## Source and storage integrity

- The source PDF remains in the location selected by the user and is not modified by OCR or indexing.
- Application databases, OCR data, normalized text, indexes, metadata, job state, and cache belong in the app's private storage.
- Persisted SAF URI permissions are used to access selected document locations.
- No passwords, access tokens, API keys, signing keys, or other secrets belong in this public repository.

## Build

The initial Milestone 0 Gradle configuration and GitHub Actions build workflow will be added in the next setup step. A successful build will produce a debug APK as a GitHub Actions artifact.

## Roadmap

The authoritative milestone scope is the SRS v1.0 (M0–M9). This README is an overview and does not replace that specification.
