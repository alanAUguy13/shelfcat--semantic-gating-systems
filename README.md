# shelfcat--semantic-gating-systems
Shelfcat semantic -gating systems, optimizations for robotics and warehouse industries worldwide
# ShelfCat Core

**ShelfCat Solutions LLC**  
Edge-first semantic gating layer with cryptographic watermark and audited enforcement.

ShelfCat reduces AI inference cost by **2–5×** by enforcing physical constraints and eliminating unnecessary GPU work at the edge.

This repository is the **open-core** of ShelfCat v4.2.

---

## Core Capabilities

- **Semantic Gating** – decides *if inference is even allowed* before any expensive compute
- **Color-by-Number (CBN) Quantization** – SIMD-accelerated palette mapping
- **True 2D Spatial Binning** – location-aware feature compression
- **Cryptographic Hashing** – SHA-256 of every raw input and every emitted fact
- **Cryptographic Watermark** – HMAC-SHA256 watermark on every StructuredFact
- **Audited Logs** – append-only, hash-chained audit trail

---

## Pipeline

Raw Sensor Buffer ↓ Ingestion (zero-copy) ↓ Normalize (SIMD CBN + 2D Spatial Binning) ↓ Rust Gate (physical rules + residual noise) ↓ Emit StructuredFact + Cryptographic Watermark ↓ Hash-chained Audit Log
---

## StructuredFact

Every fact that leaves the edge is cryptographically bound:

```rust
pub struct StructuredFact {
    pub id: Uuid,
    pub event_type: String,
    pub zone_or_slot: u32,
    pub confidence: f32,
    pub uncertainty: f32,
    pub residual_noise: f32,
    pub timestamp_ms: u64,
    pub original_hash: String,   // SHA-256 of raw input
    pub fact_hash: String,       // SHA-256 of fact content
    pub watermark: String,       // HMAC-SHA256 watermark
}

Cryptographic Enforcement
	•	Original Hash – SHA-256 of the raw sensor buffer
	•	Fact Hash – SHA-256 of the canonical fact content
	•	Watermark – HMAC-SHA256 using a secret key (replace in production)
	•	Audit Log – every stage is recorded with a hash chain (prev_hash → entry_hash)
This makes every emitted fact tamper-evident and traceable.

Open-Core Boundary
Open in this repository
	•	Ingestion
	•	SIMD CBN quantization
	•	2D spatial binning
	•	Gating engine
	•	Schemas
	•	Cryptographic hashing & watermarking primitives
	•	Hash-chained audit log
Private (ShelfCat Solutions LLC)
	•	Full planogram / geometry models
	•	Multi-agent bot coordination
	•	Smart building energy governor
	•	Advanced audio / thermal / multi-sensor paths
	•	Hosted services and enterprise support

Quick Start
cargo add shelfcat-core
use shelfcat_core::*;

fn main() -> Result<(), Box> {
    let norm_cfg = NormalizeConfig::default();
    let gate_cfg = GateConfig::default();
    let crypto_cfg = CryptoConfig::default(); // replace key in production
    let audit = AuditLog::new();

    let width = 640;
    let height = 480;
    let raw = vec![0u8; (width * height * 3) as usize];

    match process_vision_edge(
        raw,
        width,
        height,
        1_720_000_000_000,
        4,
        &norm_cfg,
        &gate_cfg,
        &crypto_cfg,
        &audit,
    )? {
        Some(fact) => {
            println!("Emitted fact: {}", fact.id);
            println!("Watermark: {}", fact.watermark);
        }
        None => println!("Frame dropped by gate"),
    }

    Ok(())
}

License
MIT OR Apache-2.0
Copyright © 2025–2026 ShelfCat Solutions LLC. All rights reserved.
Commercial licensing and institutional stewardship inquiries available.
This README is ready for direct copy-paste into the root of the repository.
