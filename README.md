# DCTLs for DaVinci Resolve

A collection of simple, conceptual DCTLs that turned out interesting enough to share with the world.  
No overengineering — just practical, creative tools.

**System Requirements:** 
* DaVinci Resolve Studio 19.1 and newer;
* GPU: NVIDIA or Apple Silicon. Not tested on other systems.

---

### Lazy Banding

Turns light banding into a creative tool. Works in any color space. Even ones that don't exist yet. How? It's a mask.

[Learn more in the video](https://youtu.be/WQOc0QRXqgM)

---

### Lazy Bleach

Creates a Bleach Bypass-like look by finding an average color of the current frame and applying it on top of the source image using a custom blend mode.

> [!CAUTION]
> 
> Unusable on a low-end PC.
> 
> Almost unusable on timelines larger than 4K.
> 
> Lower the quality value very carefully!

[Learn more in the video](https://www.youtube.com/watch?v=gM-Ja1gioj4)

---

### Lazy Blur

Blurs per pixel in random directions. Perfect for filmic softness, glass blur effects, or stylising graphics. Works great with Lazy Grain DCTL.

[Learn more in the video](https://www.youtube.com/watch?v=oz4jkEMOCYg)

---

### Lazy Grain

Adds film grain by applying random Lift, Gamma, Gain, Offset, and subtractive saturation **per pixel**.  
No noise textures, no scanned film analysis — just lazy randomness.

[Learn more in the video](https://youtu.be/EV1LnvAtIL4)

---

### Pinch Color
A local color corrector centered on any color you pick. Rotate hue, shape saturation and brightness contrast around the target, or pinch scattered shades into one — with a soft spherical mask keeping everything else untouched. Color-space-unaware.

[Learn more in the video](https://www.youtube.com/watch?v=xt75a0cYWfE)

---

### Saturation RGB

DaVinci Resolve’s native HSV saturation looks great, until it destroys your shadows.  
This custom RGB‑based DCTL gives you clean, artifact‑free saturation.

**Includes 7 modes:**  
- Subtractive  
- Standard  
- Additive  
- Middle‑base  
- Channel‑specific (R, G, B)  

[Learn more in the video](https://youtu.be/gx2KwL1FD7Y)

---

## 🔌 My OpenFX Plugin Concepts

- [**QRCoder**](https://github.com/nikita-petrovich/OFX-QRCoder) – Generate QR codes directly inside DaVinci Resolve or any OpenFX host.  
- [**Blend Mode**](https://github.com/nikita-petrovich/nikita-blend-mode) – An original composite mode (`a + luma(a) − b`) that could be used to create a unique bleach‑bypass style effect.

---

## 📁 Installation

- If this is your first DCTL, simply drag the .dctl file into your Resolve LUT folder, then restart DaVinci to see it in the list of DCTLs in OpenFX.
- To locate the LUT folder in your system, open DaVinci Resolve - go to Color Page - open LUTs tab - right click on the LUTs folder - reveal in Finder (on MacOS) or its equivalent in Windows and Linux.

---

### Contacts

[Instagram](https://www.instagram.com/nikita.petroovich/) | [YouTube](https://www.youtube.com/@nikita.petrovich) | [Vimeo](https://vimeo.com/petrovichnik) 

> [!NOTE]
>
> [**aescripts**](https://aescripts.com/authors/m-p/nikita-petrovich/) is the only seller of my DCTLs – no other marketplaces or direct sales.
