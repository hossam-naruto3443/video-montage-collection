# Glitch and retro shaders / شيدرز جليتش وريترو

12 fragment shaders (MIT) for glitch, VHS, CRT and retro looks, plus the shared vertex shader. They are GLSL, so they run in WebGL, GLES, Metal and any shader host (browser, app, game engine). They are not a drag-and-drop preset for CapCut - use them where you can run a shader.
١٢ شيدر (MIT) لأشكال الجليتش و VHS و CRT والريترو، ومعاهم الشيدر العمودي المشترك. دي شيدرز GLSL بتشتغل في WebGL و GLES و Metal وأي برنامج بيشغل شيدر (متصفح، تطبيق، محرك ألعاب). مش بريسيت جاهز لكاب كات - تستخدمها في مكان بيشغل شيدر.

| File | What it is / ايه ده |
|---|---|
| 1-data-glitch.glsl | Data glitch - blocky digital tearing. جليتش داتا وتقطيع رقمي |
| 2-vhs.glsl | VHS tape look - tracking noise, colour bleed, grain lines. شكل شريط VHS قديم |
| 3-crt.glsl | Old CRT screen - scanlines, vignette, glow. شاشة CRT قديمة |
| 4-scanlines.glsl | Scanlines overlay in any colour. خطوط سكان لاين بأي لون |
| 5-rgb-shift.glsl | Channel split - shifts red and blue apart for a chromatic look. إزاحة قنوات RGB |
| 6-pixel-sort.glsl | Pixel sorting - stretches bright pixels into streaks. بيكسل سورت |
| 7-8bit.glsl | Retro 8-bit palettes (CGA, EGA, Game Boy). باليت ريترو ٨ بت |
| 8-halftone.glsl | Halftone print dots. هاف تون نقط طباعة |
| 9-duotone.glsl | Two-colour duotone with your own shadow and highlight colours. دوتون بلونين |
| 10-grain.glsl | Film grain with adjustable size. حبيبات فيلم بحجم متغير |
| 11-kaleidoscope.glsl | Kaleidoscope mirror. كاليدوسكوب |
| 12-wave.glsl | Wave distortion - horizontal, vertical or radial. تمويج الصورة |

| 13-common.vert | Shared fullscreen-quad vertex shader, needed by all of them. الشيدر العمودي المشترك |

Every shader takes `u_texture` (the frame) and `u_resolution`, plus its own knobs: for example `2-vhs.glsl` takes `u_track`, `u_noise` and `u_bleed`, and `1-data-glitch.glsl` has its own intensity and seed.
كل شيدر بياخد `u_texture` (الفريم) و `u_resolution`، وكمان إعداداته: مثلاً `2-vhs.glsl` بياخد `u_track` و `u_noise` و `u_bleed`.

- License / الرخصة: MIT (see 14-LICENSE-MIT-glitch-core.txt), by GlitchForge.
- Source / المصدر: https://github.com/samplemaple/glitch-core (it has 19 effects and demos for web, iOS and Android).
