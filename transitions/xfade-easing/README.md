# FFmpeg xfade transitions and easings / ترانزيشن و إيزينج لـ FFmpeg

Ready-made FFmpeg `xfade` expressions: 197 transitions and 87 easing curves, pre-computed so you paste them straight into a command line. Use them to make cuts and wipes move with weight instead of the flat default.
إكسبريشنات `xfade` جاهزة لـ FFmpeg: ١٩٧ ترانزيشن و٨٧ منحنى إيزينج، محسوبة مقدمًا عشان تلزقها في الكوماند لاين على طول. بتستخدمها عشان القطع والمسح يبقى له إحساس وحركة بدل الديفولت المسطح.

| File | What it is / ايه ده |
|---|---|
| 1-generic-easings-inline.txt | 87 generic easing formulas (linear, quadratic, cubic, quartic, quint, sine, expo, circ, back, elastic, bounce, in/out/in-out), one line each for `-filter_complex`. ٨٧ معادلة إيزينج عامة، سطر لكل واحدة |
| 2-generic-easings-script.txt | The same 87 easings in multi-line form for `-/filter_complex` script files. نفس الـ٨٧ بس بشكل متعدد السطور لملفات السكربت |
| 3-xfade-easings-inline.txt | The same 87 easings written for `xfade` (progress is `P`). نفس الـ٨٧ مكتوبة لـ xfade والتقدم فيها `P` |
| 4-xfade-easings-script.txt | Those 87 xfade easings in multi-line form. الـ٨٧ بشكل متعدد السطور |
| 5-eased-transitions-rgb24-inline.txt | 197 transitions with the easing already applied, rgb24, one line each. ١٩٧ ترانزيشن بالإيزينج جاهز، rgb24 |
| 6-eased-transitions-rgb24-script.txt | The same 197 for script files. نفس الـ١٩٧ لملفات السكربت |
| 7-eased-transitions-yuv420p-inline.txt | The same 197, yuv420p pixel format. نفس الـ١٩٧ بصيغة yuv420p |
| 8-eased-transitions-yuv420p-script.txt | The same 197, yuv420p, script form. نفس الـ١٩٧ yuv420p بشكل سكربت |
| 9-uneased-transitions-rgb24-inline.txt | The same 197 transitions with no easing (linear), rgb24. نفس الـ١٩٧ من غير إيزينج |
| 10-uneased-transitions-rgb24-script.txt | The same, script form. نفس الحاجة بشكل سكربت |
| 11-uneased-transitions-yuv420p-inline.txt | The same, yuv420p. نفس الحاجة yuv420p |
| 12-uneased-transitions-yuv420p-script.txt | The same, yuv420p, script form. نفس الحاجة yuv420p سكربت |
| 13-LICENSE-MIT-xfade-easing.txt | MIT licence, Copyright (c) 2025 Raymond Luckhurst. رخصة MIT |

How to use one / طريقة الاستخدام: pick a name from a file (for example `CIRCLECLOSE`) and paste the line after it as the `expr`. The first part of an eased expression is the easing curve, which stores the eased progress in `st(0)`; the second part is the transition, which reads it with `ld(0)`.
اختار اسم من الملف (مثلًا `CIRCLECLOSE`) والزق السطر اللي بعده في `expr`. الجزء الأول من الإكسبريشن هو منحنى الإيزينج وبيخزن التقدم في `st(0)`، والجزء التاني هو الترانزيشن وبيقراه بـ `ld(0)`.

```shell
ffmpeg -i first.mp4 -i second.mp4 -filter_complex "
  xfade=duration=3:offset=1:transition=custom:expr='
    st(0, if(lt(P, 0.5), 4 * P^3, 1 - 4 * (1-P)^3)) ;
    if(gt(Y, H*(1-ld(0))), A, B)
  '" out.mp4
```

Pick `rgb24` when your filter chain works in rgb24, `yuv420p` when it works in yuv420p; the expressions differ because the colour maths differs. Use the `-script` files when you keep the filter chain in a file, the `-inline` ones for a one-line command.
اختار `rgb24` لما الشين بتاعك بيشتغل بـ rgb24، و`yuv420p` لما بيشتغل بـ yuv420p، لأن الإكسبريشنات مختلفة لاختلاف حساب اللون. استخدم ملفات `-script` لما تحط الفلتر في ملف، و`-inline` للكوماند في سطر واحد.

- License / الرخصة: MIT (see 13-LICENSE-MIT-xfade-easing.txt), Copyright (c) 2025 Raymond Luckhurst.
- Source / المصدر: https://github.com/scriptituk/xfade-easing (also ships a patched xfade filter with CSS easings, a CLI generator, and 15 ported GLSL transitions).
