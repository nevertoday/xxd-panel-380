---
name: xxd-panel-380
description: "XXD Panel 380｜Striped Crayon Journal: pairs the photograph with a crayon-doodle journal illustration on a cool grey-white ground. It distils the subject and one object into a large and a small simple doodled form in wobbly crayon contours with occasional solid black fills, crossing the edge of a hard-edged rectangle of fine pastel horizontal stripes softened from the photo's dominant colour. Offset to the lower right for an L-shaped upper-left margin, the block anchors the large form at upper left, the small object at lower right, a few sparse marks, and three stepped crayon lines noting concrete details from the photo (simplified characters when Chinese). Outputs PNG top-bottom or left-right comparisons, design-only images, or phone/tablet/desktop/watch wallpapers, from one photo or a folder. Use when the user invokes xxd-panel-380 or asks for a crayon doodle journal, pastel striped block or childlike line sketch from a photo."
---

# XXD Panel 380

Create finished PNG artwork from the current user-supplied photograph or image directory. Read `references/original-prompt/zh-CN.md` completely immediately before every generation. That Chinese source brief is the sole creative and aesthetic authority; never summarise, translate, blend, or replace it with this file, a README, a sample, or another Panel.

Read `references/soldier-runtime.md` completely immediately before building every generation request. It is the sole family runtime contract for parameters, preference reuse, directory batches, preflight, prompt assembly, bitmap execution, output isolation, and acceptance. This Skill must not write a second art direction or a second runtime.

## Panel-specific overlay

The artwork keeps the photograph in its true look in the upper half and turns the lower half into a crayon-doodle journal illustration on a cool grey-white ground. It distils the photograph's main subject and one companion object into two simple doodled forms, one large and one small, drawn with wobbly crayon contours and occasional solid black fills rather than detailed rendering. Behind them sits a hard-edged rectangle filled with fine horizontal stripes, and the loose crayon linework crosses the regular striped border to break out of its frame. The stripe hue comes from the photograph's dominant colour softened into a clean, translucent high-key pastel palette unified in low contrast, with only the black crayon line as an accent to keep an easy, childlike, fresh everyday-vignette feel. Offset toward the lower right, the striped rectangle leaves an L-shaped negative space at the upper left; the large form straddles its upper-left corner while the small object sits in the opposite lower-right corner as an asymmetric counterweight, with a few small marks scattered sparsely around. On the upper part of the rectangle, the same crayon writes three short stepped lines of journal jotting in any requested language, using simplified characters for Chinese, naming only concrete objects, actions or places from the photograph. Reject a full-scene copy, dark or high-contrast colours, slick vector or photographic rendering below, drawings kept tidy inside the striped rectangle, cluttered decorative marks, symmetrical layouts, traditional Chinese characters, and reflective or moralising captions.

These overlay rules add to `references/soldier-runtime.md`. They never replace the source brief or the family runtime contract.

Write every selected final PNG directly inside one fresh task directory under `~/Desktop/xxd/xxd-panel-380/` (or the explicit `--out` root). Use collision-safe filenames; do not create source, mode, or size subdirectories and do not generate an automatic contact sheet.

## References

- `references/soldier-runtime.md` — family runtime contract used at generation time
- `references/original-prompt/zh-CN.md` — canonical source brief used at runtime
- `references/original-prompt/README.md` — translation index and authority note
- `references/runtime-preferences.md` — safe delivery-preference reuse
- `references/sample-workflow.md` — sample-artwork maintenance only; never a runtime prerequisite
- `references/xxd-panel-380-prompt.zh-CN.md` and `.en.md` — delivery adapter notes matching the family runtime blocks
