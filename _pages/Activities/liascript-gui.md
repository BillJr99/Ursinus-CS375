<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS375/gh-pages/_pages/Activities/liascript-gui.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# GUI: Progressive Web Apps, Python GUIs and Color

A good interface runs where the user is and is readable by everyone. Today we look at a Progressive Web App (PWA), a Python GUI, and the rules for choosing colors that people can see.

**By the end of today you can:**

- Explain how a PWA names, fills and caches its page content
- Connect a GUI input and display with a callback
- Choose a color palette and check its contrast against WCAG
- Add a second cue so color is never the only signal

<details><summary>Speaker notes</summary>

Three short parts: a static PWA, a dynamic PWA that calls a web service, and a Python GUI. Color comes last because it applies to all of them. Plan about half the class for the first two parts.

</details>

## A Static PWA

Open the [static PWA example](https://www.billmongan.com/Ursinus-CS375/assets/code-viewer.html?zip=https%3A%2F%2Fraw.githubusercontent.com%2FBillJr99%2FUrsinus-CS375%2Fgh-pages%2Ffiles%2Freplit%2Fpwa-example-static-linkclass.zip&title=pwa%20example%20static%20linkclass) and review it as a class.

**Discuss:**

- How do we name elements in HTML5 so we can update them? What is the main body element we update?
- Which JavaScript command sets the content of a page element?
- How do we make each list item a box, and place the boxes in a grid that resizes?
- How does the service worker intercept a fetch and serve the content from a local cache?

**Do:** Load the page in Chrome on your phone, if you have one. From the Chrome menu, add the app to your home screen. Change the navigation color and the home screen icon.

<details><summary>Speaker notes</summary>

Walk the files in order: the HTML with its element IDs, the script that sets the content, the CSS grid, then the service worker. The service worker is the new idea, so give it time.

</details>

## A Dynamic PWA

The [dynamic example](https://www.billmongan.com/Ursinus-CS375/assets/code-viewer.html?zip=https%3A%2F%2Fraw.githubusercontent.com%2FBillJr99%2FUrsinus-CS375%2Fgh-pages%2Ffiles%2Freplit%2Fpwa-example-dynamic.zip&title=pwa%20example%20dynamic) gets its data from a backend web service.

**Discuss:**

- In `script.js`, where has the `courses` array gone?
- How did the service worker change so that remote data calls go to the web server?
- What happens if the server's data changes? What could we do about it?

<details><summary>Speaker notes</summary>

The array moved to the server and the script now fetches it. The service worker must not serve old data forever, so students should propose a refresh rule, such as network first or a version number on the cache.

</details>

## A Python GUI

Watch the [video](https://www.youtube.com/watch?v=wuzV9P8geDg) and open the [GUI example](https://www.billmongan.com/Ursinus-CS375/assets/code-viewer.html?zip=https%3A%2F%2Fraw.githubusercontent.com%2FBillJr99%2FUrsinus-CS375%2Fgh-pages%2Ffiles%2Freplit%2FGUIExample.zip&title=GUIExample).

**Discuss:** In your own words, what is a callback function?

**Do:** Design a GUI with `pygubu-designer` that has an input and a display, and connect them with a callback.

**Do:** Choose one basic UI design principle (see [User Interface Design Basics](https://www.usability.gov/what-and-why/user-interface-design.html)) and explain it with an example. A sketch is fine.

<details><summary>Speaker notes</summary>

A callback is a function we hand to the GUI, and the GUI calls it when something happens, such as a button press.

</details>

## Choose a Palette

Pick a small, fixed palette once and reuse it everywhere. Consistency helps usability. Tools such as [Coolors](https://coolors.co/), [Adobe Color](https://color.adobe.com/) and [Material Design's palette builder](https://m2.material.io/design/color/the-color-system.html) build a palette from one starting color.

The 60-30-10 rule splits color use like this:

| Share | Role | Example in a web app |
|---|---|---|
| 60% | Dominant, neutral | Page and card backgrounds |
| 30% | Secondary | Navigation bars, headers, panels |
| 10% | Accent | Buttons, links, highlights, alerts |

The accent is scarce, so it stands out. If everything is an accent, nothing is.

**Do:** Choose a palette for your project, split it by the 60-30-10 rule, and write the hex codes in your Objects/API Summary design checklist.

<details><summary>Speaker notes</summary>

Students tend to pick colors one widget at a time. Ask them to pick the whole palette before they style anything.

</details>

## Contrast You Can Calculate

WCAG defines a contrast ratio between text and its background:

```
contrast = (L1 + 0.05) / (L2 + 0.05)
```

`L1` and `L2` are the relative luminances (0 for black, 1 for white) of the lighter and darker colors. Luminance is a weighted sum of the linearized red, green and blue channels:

```
L = 0.2126 * R + 0.7152 * G + 0.0722 * B
```

Each channel is first converted from 0-255 to a 0-1 value `c'`, then corrected: `c = ((c' + 0.055) / 1.055) ^ 2.4` when `c'` is above 0.03928, else `c = c' / 12.92`. Green carries the most weight because the eye is most sensitive to green.

The ratio runs from 1:1 (identical colors) to 21:1 (black on white). Level AA needs:

- 4.5:1 for normal body text
- 3:1 for large text (18pt or larger, or 14pt bold) and for UI components and icons
- 7:1 for the stricter Level AAA body text

**Worked example:** gray `#767676` on white. Each channel is 118/255 = 0.4627, which corrects to 0.1811. White is 1.0. The ratio is (1.0 + 0.05) / (0.1811 + 0.05) = 4.54. This gray barely passes AA for body text, and anything lighter fails.

**Do:** Check your body text color against your background in the [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/). What is the ratio? Does it pass AA? AAA? See also [Understanding WCAG Contrast](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html).

<details><summary>Speaker notes</summary>

Do not ask students to compute by hand more than once. The worked example shows what the checker does for them.

</details>

## Color Blindness

About 8% of men and 0.5% of women have some color-vision deficiency, most often trouble telling red from green.

1. Never use color alone to carry meaning. Add an icon, a label, a pattern or a position, such as a red X and the word "failed". WCAG requires this.
2. Avoid red and green as a pair. Blue and orange is a common safe pair.
3. Test your palette in a simulator such as [this one](https://davidmathlogic.com/colorblind/). It shows your colors under protanopia, deuteranopia and tritanopia.
4. Start from a color-blind-safe palette, such as [Paul Tol's](https://sronpersonalpages.nl/~pault/) or [ColorBrewer](https://colorbrewer2.org/).

**Discuss:** Do any two colors that mean different things in your UI look the same in the simulator? What second cue will you add?

**Do:** Find a real website that fails one of these rules. Take a screenshot and propose the smallest fix that makes it pass.

<details><summary>Speaker notes</summary>

Exit check: ask three students to name the second cue in their own design.

</details>
