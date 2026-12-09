# Print and illustration looks / لووكات طباعة ورسم

12 shaders (MIT) that turn footage into print, ink or paint: halftone screens, crosshatch, engraving, dithering, paper, torn paper, sumi-e, watercolour, toon and ink. They are small ES modules (GLSL inside, plus a small mount helper), so they run in a browser with WebGL, in Three.js, in Remotion, or as a reference you port to Resolve or After Effects. They are not a drag-and-drop preset for CapCut.
١٢ شيدر (MIT) بيحوّلوا الفيديو لطباعة أو حبر أو رسم: هاف تون، كروس هاتش، نقش، ديزر، ورق، ورق مقطوع، سومي-إي، ألوان مائية، توون وحبر. كل واحد موديول ES صغير (جواه GLSL ومعاه مساعد صغير للتشغيل)، فبيشتغل في المتصفح بـ WebGL أو في Three.js أو Remotion، أو تاخده مرجع تنقله لـ Resolve أو أفتر إفكتس. مش بريسيت جاهز لكاب كات.

| File | What it is / ايه ده |
|---|---|
| 9-halftone.js | Image as print: one ink of dots, or four rotated CMYK screens. الصورة مطبوعة: حبر واحد نقط، أو أربع شاشات CMYK |
| 10-crosshatch.js | Crosshatch pencil shading over the frame. تهشير قلم رصاص على الفريم |
| 11-engraving.js | Engraved line shading, like old banknote art. نقش بخطوط زي رسومات العملات القديمة |
| 12-dither.js | Bayer / ordered dithering to a small palette. ديزر مرتب على باليت صغير |
| 13-dither-image.js | Dithers a still image into the frame. ديزر لصورة ثابتة جوه الفريم |
| 14-paper.js | Paper surface: fibres, folds and grain. سطح ورق بألياف وثنيات وحبيبات |
| 15-papercut.js | Layered paper-cut look with soft shadows. طبقات ورق مقطوع بظلال ناعمة |
| 16-torn-paper.js | Torn paper edge reveal. كشف بحرف ورق مقطوع |
| 17-sumi-e.js | Sumi-e ink wash. حبر سومي-إي |
| 18-watercolour.js | Watercolour bleed and pooling. ألوان مائية بتسييح وتجميع |
| 19-toon.js | Flat toon shading with outlines. توون مسطح بخطوط تحديد |
| 20-ink.js | Ink bleed and bleed-through lines. حبر بيسيح وخطوط |
| 4-runtime.js | Shared runner: mounts a shader on a canvas, handles size, time and pointer. المساعد المشترك: بيشغّل الشيدر على كانفس |
| 5-texture.js | Helper that feeds an image, canvas or URL into a shader. مساعد بيدخّل صورة أو كانفس أو لينك للشيدر |
| 6-pointer.js | Helper for pointer/touch position uniforms. مساعد لإحداثيات الماوس واللمس |
| 8-glyphs.js | Helper for glyph (character) grids. مساعد لشبكة الحروف |

Every shader takes the frame plus its own options: `9-halftone.js` has `mode` (mono/cmyk), `shape` (dots, lines, squares, crosses), `size` and `angle`; `12-dither.js` has its matrix and palette; `18-watercolour.js` has bleed and edge knobs. Keep the numbered file names: the imports point at `./4-runtime.js` and the other helpers, so renaming a helper breaks the pack.
كل شيدر بياخد الفريم وكمان إعداداته: `9-halftone.js` فيه `mode` (حبر واحد أو CMYK) و`shape` (نقط، خطوط، مربعات، صلبان) و`size` و`angle`؛ `12-dither.js` فيه المصفوفة والباليت؛ `18-watercolour.js` فيه التسييح والحواف. سيب أسماء الملفات بالأرقام زي ما هي: الـ imports بتشاور على `./4-runtime.js` وباقي المساعدين، فتغيير اسم مساعد بيكسر الباكدج.

- License / الرخصة: MIT (see 21-LICENSE-MIT-ittybitty.txt), Copyright (c) 2026 Blake.
- Source / المصدر: https://github.com/blakecyze/ittybitty-shaders (75 shaders, MIT, each one a small ES module).
