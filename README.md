# Performance-based seismic design of steel frames

**Where does a steel frame begin to fail, and how does moving the bracing change that sequence?** This study follows three ground-plus-three-storey frames through a nonlinear static pushover analysis. The most useful figures pair a capacity curve for the whole frame with a map of the individual members under stress.

[Read the 42-slide study](SOP%20PPT_Namit%20Shrivastava_2020A2PS1767P%20%28FINAL%29.pdf) · [Download the PowerPoint](SOP%20PPT_Namit%20Shrivastava_2020A2PS1767P.pptx)

*Namit Shrivastava · Department of Civil Engineering, BITS Pilani · Supervised by Dipendu Bhunia*

## The comparison

Slide 24 puts the three geometries side by side. The first frame resists lateral load through its moment connections. The next two introduce diagonal bracing in different bays. The study uses the damage patterns in the first two layouts to motivate the placement of the internal braces.

```mermaid
flowchart TD
    A["Select a performance objective"] --> B["Define geometry, sections and gravity loads"]
    B --> C["Moment frame"]
    B --> D["External bracing"]
    C --> E["Track plastic hinges as lateral load rises"]
    D --> E
    E --> F["Identify critical members"]
    F --> G["Evaluate an internal bracing layout"]
    G --> H["Compare capacity curves and member states"]
```

## How to read the figures

A capacity curve plots base shear against displacement at the control point. The accompanying diagrams show where plastic hinges form. The study uses three reference levels from FEMA 356 — immediate occupancy (IO), life safety (LS) and collapse prevention (CP).

| Frame | Slides | What to look for |
|---|---|---|
| Moment frame | 30–33 | Follow columns 5 and 8 as the load increases. The report places their first failure at 4,260.87 kN of base shear. Compare the member map in Figure 9 with the drop in Figure 10. |
| External bracing | 34–36 | The frame carries more lateral load before the braces begin to fail. Figures 14 and 15 show how the failure pattern changes as load redistributes. |
| Internal bracing | 37–39 | Columns 10 and 11 approach the collapse prevention limit. The study reports no member failure by the final load step for this layout. |

The slides make a useful distinction between **reaching a performance limit** and **observing member failure**. Comparing the curves alone would miss which columns or braces governed the response. The captions on slides 38–39 repeat the external-frame label. The section heading on slide 37 and the accompanying discussion identify this as the internal-bracing case.

## Further reading

Slides 1–17 introduce hazard levels, performance objectives and response spectra. Slides 18–23 discuss magnetorheological dampers in a separate asymmetric building example. Slides 24–29 describe the STAAD.Pro Advanced setup used in the frame comparison. The conclusions and references are on slides 40–41.

This repository contains the presentation in two formats. The original STAAD.Pro model files are unavailable here, so the numerical results describe the cases reported in the study. They are specific to the chosen geometry, loading and analysis settings.
