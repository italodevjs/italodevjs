# Italo

Software developer based in Brazil. Interested in application security, deterministic systems and tools that make their assumptions visible.

My work spans full-stack product engineering and focused, browser-local engineering tools — from running a creator platform to developing photographs, reasoning about time, inspecting geometry and understanding certificate lifecycles.

## Featured project

### [Caliber](https://caliber.lol) — Creator platform

**My flagship full-stack project.** A biolink platform that gives creators a personalized home for their online identity, with customizable profiles, social integrations, audio, analytics and premium features. Built and operated independently, from product design and frontend to database, payments, infrastructure and incident response.

- **Product:** personalized profiles, creator dashboard, analytics, live social integrations and administration.
- **Engineering:** Next.js, TypeScript, PostgreSQL, Supabase Auth and row-level security, Cloudflare Workers/R2 and Vercel.
- **Infrastructure:** read-through media CDN, idempotent payment processing, automated tests and CI.
- **Scale:** 310 registered profiles in the restored database (November 2026).

[Visit Caliber](https://caliber.lol) · [Source and technical documentation](https://github.com/italodevjs/caliber)

---

## Selected work

### Working Print

A photographic workbench with real pixel processing, before/after comparison and portable adjustment recipes. A separate Python renderer implements the same sRGB equations, with cross-language parity tests.

[Open the workbench](https://italodevjs.github.io/working-print/) · [Source](https://github.com/italodevjs/working-print) · [Algorithms](https://github.com/italodevjs/working-print/blob/main/docs/architecture.md) · [Study guide](https://github.com/italodevjs/working-print/blob/main/docs/study-guide.md)

### Early / Late

A playable rhythm timing laboratory with original synthesized audio, an editable chart and recorded replay. Its judgment engine separates song time from browser frames and handles chords, holds and interrupted runs explicitly.

[Play a study](https://italodevjs.github.io/early-late/) · [Source](https://github.com/italodevjs/early-late) · [Architecture](https://github.com/italodevjs/early-late/blob/main/docs/ARCHITECTURE.md) · [Study guide](https://github.com/italodevjs/early-late/blob/main/docs/STUDY.md)

### Section Plane

A local STL/OBJ inspection tool with topology diagnostics, actual section intersections and two-point surface measurements. It withholds volume when its consistency checks fail and documents what those checks cannot prove.

[Inspect a mesh](https://italodevjs.github.io/section-plane/) · [Source](https://github.com/italodevjs/section-plane) · [Geometry model](https://github.com/italodevjs/section-plane/blob/main/docs/ARCHITECTURE.md) · [Study guide](https://github.com/italodevjs/section-plane/blob/main/docs/STUDY_GUIDE.md)

### Not After

A public-certificate workbench with DER fingerprint deduplication, reproducible UTC evaluation and a sweep over declared renewal windows. Metadata inspection is kept separate from TLS trust validation.

[Inspect certificates](https://italodevjs.github.io/not-after/) · [Source](https://github.com/italodevjs/not-after) · [Inspection model](https://github.com/italodevjs/not-after/blob/main/docs/ARCHITECTURE.md) · [Study guide](https://github.com/italodevjs/not-after/blob/main/docs/STUDY.md)

## Engineering interests

TypeScript and JavaScript · Python · SQL · Luau

Input validation, data structures, computational geometry, colour processing, reproducible tests and clear security boundaries. Browser-local execution is a deliberate choice for the four standalone workbenches above: it avoids uploading files and keeps the demonstrations independent of a paid service.

## Project documentation

The standalone workbenches document their implementation, assumptions, tests and limitations, and include exercises for understanding and extending the code. Caliber documents its production architecture, security decisions and operational trade-offs.

[caetanoitalo60@gmail.com](mailto:caetanoitalo60@gmail.com)
