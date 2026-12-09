# Print and illustration looks / لووكات طباعة ورسم

12 shaders (MIT) that turn footage into print, ink or paint: halftone screens, crosshatch, engraving, dithering, paper, torn paper, sumi-e, watercolour, toon and ink. They are small ES modules (GLSL inside, plus a small mount helper), so they run in a browser with WebGL, in Three.js, in Remotion, or as a reference you port to Resolve or After Effects. They are not a drag-and-drop preset for CapCut.
١٢ شيدر (MIT) بيحوّلوا الفيديو لطباعة أو حبر أو رسم: هاف تون، كروس هاتش، نقش، ديزر، ورق، ورق مقطوع، سومي-إي، ألوان مائية، توون وحبر. كل واحد موديول ES صغير (جواه GLSL ومعاه مساعد صغير للتشغيل)، فبيشتغل في المتصفح بـ WebGL أو في Three.js أو Remotion، أو تاخده مرجع تنقله لـ Resolve أو أفتر إفكتس. مش بريسيت جاهز لكاب كات.

| File | What it is / ايه ده |
|---|---|
| 1-halftone.js | Image as print: one ink of dots, or four rotated CMYK screens. الصورة مطبوعة: حبر واحد نقط، أو أربع شاشات CMYK |
| 2-crosshatch.js | Crosshatch pencil shading over the frame. تهشير قلم رصاص على الفريم |
| 3-engraving.js | Engraved line shading, like old banknote art. نقش بخطوط زي رسومات العملات القديمة |
| 4-dither.js | Bayer / ordered dithering to a small palette. ديزر مرتب على باليت صغير |
| 5-dither-image.js | Dithers a still image into the frame. ديزر لصورة ثابتة جوه الفريم |
| 6-paper.js | Paper surface: fibres, folds and grain. سطح ورق بألياف وثنيات وحبيبات |
| 7-papercut.js | Layered paper-cut look with soft shadows. طبقات ورق مقطوع بظلال ناعمة |
| 8-torn-paper.js | Torn paper edge reveal. كشف بحرف ورق مقطوع |
| 9-sumi-e.js | Sumi-e ink wash. حبر سومي-إي |
| 10-watercolour.js | Watercolour bleed and pooling. ألوان مائية بتسييح وتجميع |
| 11-toon.js | Flat toon shading with outlines. توون مسطح بخطوط تحديد |
| 12-ink.js | Ink bleed and bleed-through lines. حبر بيسيح وخطوط |
| 13-runtime.js | Shared runner: mounts a shader on a canvas, handles size, time and pointer. المساعد المشترك: بيشغّل الشيدر على كانفس |
| 14-texture.js | Helper that feeds an image, canvas or URL into a shader. مساعد بيدخّل صورة أو كانفس أو لينك للشيدر |
| 15-pointer.js | Helper for pointer/touch position uniforms. مساعد لإحداثيات الماوس واللمس |
| 16-glyphs.js | Helper for glyph (character) grids. مساعد لشبكة الحروف |

Every shader takes the frame plus its own options: `1-halftone.js` has `mode` (mono/cmyk), `shape` (dots, lines, squares, crosses), `size` and `angle`; `4-dither.js` has its matrix and palette; `10-watercolour.js` has bleed and edge knobs. Keep the numbered file names: the imports point at `./13-runtime.js` and the other helpers, so renaming a helper breaks the pack.
كل شيدر بياخد الفريم وكمان إعداداته: `1-halftone.js` فيه `mode` (حبر واحد أو CMYK) و`shape` (نقط، خطوط، مربعات، صلبان) و`size` و`angle`؛ `4-dither.js` فيه المصفوفة والباليت؛ `10-watercolour.js` فيه التسييح والحواف. سيب أسماء الملفات بالأرقام زي ما هي: الـ imports بتشاور على `./13-runtime.js` وباقي المساعدين، فتغيير اسم مساعد بيكسر الباكدج.

- License / الرخصة: MIT (see 17-LICENSE-MIT-ittybitty.txt), Copyright (c) 2026 Blake.
- Source / المصدر: https://github.com/blakecyze/ittybitty-shaders (75 shaders, MIT, each one a small ES module).
