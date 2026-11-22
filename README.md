# AQUA — A living ocean museum

Original browser-based aquarium with 40 fish from six CDA Fish Kit species, three exhibit moods, 28 procedural jellyfish, feeding attraction, fish selection/follow, three viewpoints, pause/speed, night lighting and optional synthesized ambience.

Run with Node.js: `node serve.mjs`, then open http://127.0.0.1:4178. All rendering code and models are bundled locally; Google Fonts is optional. Requires WebGL. No build step.

References studied:
- https://cda-social.github.io/fish/gallery — actual CC0 fish models and fish-kit.js swimming system reused; six species bundled.
- https://cda-social.github.io/fish/kit/README.md — API, coordinate conventions, licensing.
- https://att-japan.net/zh_tw/aquarium/ — original museum combines panoramic viewing, Kamo-inspired jellyfish theater, and coastal exhibits. No article text or photographs redistributed.

Artistic simulation, not a reconstruction or biological population model. Fish are enlarged for exhibition legibility; schooling follows coordinated paths, feeding applies attraction. Jellyfish are stylized procedural models. Scene placement seed is 42; upstream fish motion has its own variation. No post-processing, collision solver or ecosystem physics. Ocean and garden share the same tank architecture, with different scenery.

Third-party notices: dist/assets/FISH-LICENSE.txt; dist/vendor/THREE-LICENSE.txt.
