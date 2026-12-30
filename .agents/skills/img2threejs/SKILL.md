---
name: img2threejs
description: Reconstruct editable Three.js models or produce authorized textured GLBs from reference images; use for 3D assets, props, characters and source models for 2D sprites.
---

# img2threejs (project integration)

Upstream: https://github.com/img2threejs/img2threejs
Pinned version: 2.6.1, commit `16a211aee2b0466888be6700e42deb4794ce770b`.

The canonical checkout is `.ai-tools/img2threejs/upstream` (Git submodule). Before use, from the project root, run `git submodule update --init -- .ai-tools/img2threejs/upstream` if absent, only with network access permitted. Check `git -C .ai-tools/img2threejs/upstream rev-parse HEAD` against the pin. Stop if unavailable or mismatched; do not silently use latest.

Read `.ai-tools/img2threejs/upstream/SKILL.md` and its referenced contracts before executing the workflow. Preserve project architecture and existing skills; use only owned or authorized references. Prefer explicit procedural-generic for suitable standalone editable objects; preserve requested domains and resume state. Do not silently substitute a missing plugin/domain. Never send images to paid or external providers or install plugins without separate approval. Keep generated assets outside the submodule and validate reference likeness, geometry, performance and integration in the project's engine. For 2D projects, use only when 3D source assets or sprite render passes are useful.

This registration does not provision host runtimes or plugins; follow the pinned docs/INSTALL.md and preflight for the specific authorized task.
