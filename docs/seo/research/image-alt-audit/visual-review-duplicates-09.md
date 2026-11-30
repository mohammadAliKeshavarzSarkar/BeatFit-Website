# Batch 09 — Duplicate assets and filename optimization

Date: 2026-11-30. Pinned main 659f11f4acd4db27d8e1f8691d9dcdaf577d3627. PR #73 open at time of review; this branch independently targets main and touches only new batch-09 docs. No production modifications.

## Inventory
131 public image paths (109 raster, 22 SVG), 119 distinct blobs (97 raster, 22 SVG), ten exact duplicate groups across 22 paths, 12 redundant logical copies. Total logical file bytes 15,047,699; redundant logical bytes 2,115,780 (about 2.12 MB decimal). Git already deduplicates identical objects; removing aliases does not automatically improve page transfer or performance. All 131 paths carry SHA, byte size, extension, duplicate count, reference status and prior visual-hash match. 66 previously reviewed unique raster hashes match current tree (75 paths including aliases); 31 distinct raster hashes (34 paths) remain pending. 22 SVGs are inventory-only for visual purposes. No new pixel inspections in this batch. Visual status inherited from earlier audit registers and favicon inspection, not a renewed inspection.

## Reference boundary
28 pinned source files scanned using exact public URL path substring per line, including content, articles, metadata, selected components/styles/scripts. 94 literal occurrences across 67 paths, 64 paths have no literal hit in this scope. A configured SVG path may be replaced by inline markup at runtime. This is not a complete repository reference graph, a crawl, or an unused-asset declaration. No-hit status cannot exclude dynamic paths, encoded URLs, external links, other files, build output, older deployment, image indexing, or CDN usage. Before removal, search the complete tracked repo including decoded/encoded URLs, basename references, runtime generation, build output, metadata, CSS, configuration and deployment rules; check server/CDN logs and external/indexed usage where available. Inspect the remaining 31 raster blobs before assigning descriptive filenames; do not derive ALT from filenames. Source manifest records all scanned source revisions.

## Duplicate policy
Exact hashes only; visually similar but byte-different images are not merged. Preferred existing paths are proposals; they need not be renamed. Wrong-role coach history and analysis images should be corrected in placement before shared path selection. Blue-ring sensor has three aliases; use generic verified description until model approved. Article aliases are active, preserve both URLs until migration approved. Dated legacy duplicate groups require pixel and reference review. No deletion approval. No deduplication of brand variants, different crops, or responsive variants by appearance alone.

## Naming convention
New UI raster names: descriptive English lowercase kebab-case under appropriate assets folder. Existing meaningful Persian article filenames remain; Unicode normalization and URL encoding must be verified. No blanket transliteration or keyword stuffing. Future product photos use approved hardware terms. Filename proposal register separates optional names from image/placement replacement gates. Wildcard entries are policy, not actual filenames. P0 social image must be replaced with original approved BeatFit art; versioned URL is proposed to reduce stale previews. A rename alone is insufficient. Keep existing ALT decisions independent from naming.

## Safe migration sequence
1. Approve asset identity, rights, privacy, placement and canonical path; freeze source revision and exact mapping.
2. Publish new verified bytes or shared asset path while retaining old URLs; update source references, metadata, static shells, generated outputs and tests in one reviewed change.
3. Validate old/new HTTP status, content type, actual bytes, encoded Unicode and case, rendered images, ALT, dimensions, responsive layout, structured data, OG and Twitter. Run existing build, SEO validation and browser checks. Avoid new path collisions.
4. If retirement is necessary, use a verified permanent redirect to equivalent image where hosting supports it; otherwise retain old alias. Do not redirect unrelated replacement images as if identical. Document CDN/cache and rollback behavior. Confirm indexed-image exposure where available; no promise of ranking gains.
5. Remove only approved redundant paths after verification and rollback review; keep migration log. Measure before/after transfer for actual pages rather than extrapolating storage savings.

No source/production edits, renames, deletions, browser tests, live crawl or external usage checks performed. Next: batch 10 master dictionary, remaining visual gaps explicitly marked. 
