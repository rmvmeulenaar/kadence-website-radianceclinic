# Kadence Blocks Reference Guide (LLM-Optimized)

> **Doel:** Dit document is geoptimaliseerd voor gebruik door LLMs bij het genereren van WordPress/Kadence websites.
> **Bron:** [stellarwp/kadence-blocks](https://github.com/stellarwp/kadence-blocks)

---

## Quick Reference: Alle Gratis Blocks

| Block Name | Kadence ID | Gebruik |
|------------|------------|---------|
| Row Layout | `kadence/rowlayout` | Container voor kolommen en secties |
| Column | `kadence/column` | Kolom binnen Row Layout |
| Advanced Heading | `kadence/advancedheading` | Titels met typografie opties |
| Advanced Button | `kadence/advancedbtn` | Knoppen met iconen en hover states |
| Advanced Gallery | `kadence/advancedgallery` | Foto galerijen, carousels, sliders |
| Advanced Form | `kadence/advanced-form` | Contact/marketing formulieren |
| Image | `kadence/image` | Geavanceerde afbeeldingen |
| Info Box | `kadence/infobox` | Feature boxes met icoon/titel/tekst |
| Icon | `kadence/icon` | 1500+ SVG iconen |
| Icon List | `kadence/iconlist` | Lijsten met iconen |
| Accordion | `kadence/accordion` | Inklapbare panelen (FAQ) |
| Tabs | `kadence/tabs` | Tab navigatie |
| Testimonials | `kadence/testimonials` | Getuigenissen carousel/grid |
| Countdown | `kadence/countdown` | Afteltimer |
| Count Up | `kadence/countup` | Geanimeerde nummers |
| Progress Bar | `kadence/progress-bar` | Voortgangsbalken |
| Spacer/Divider | `kadence/spacer` | Ruimte en lijnen |
| Table of Contents | `kadence/tableofcontents` | Auto heading navigatie |
| Posts | `kadence/posts` | Blog post grids |
| Google Maps | `kadence/googlemaps` | Kaart integratie |
| Lottie | `kadence/lottie` | Animaties |
| Show More | `kadence/show-more` | Uitklapbare content |

---

## Block Details

### 1. Row Layout (`kadence/rowlayout`)

**Beschrijving:** De basis container voor alle pagina layouts. Gebruik dit als wrapper voor kolommen.

**Belangrijkste Attributen:**
```json
{
  "columns": 2,
  "colLayout": "equal|left-golden|right-golden|row",
  "tabletLayout": "inherit|row|two-equal|...",
  "mobileLayout": "inherit|row|...",
  "columnsGap": "default|none|skinny|narrow|wide|wider|custom",
  "verticalAlignment": "top|middle|bottom",
  "minHeight": 0,
  "maxWidth": 1290,
  "padding": ["sm", "", "sm", ""],
  "margin": ["", "", "", ""],
  "bgColor": "#ffffff",
  "bgImg": "url",
  "overlay": true,
  "overlayOpacity": 30
}
```

**Layout Opties:**
- `equal` - Gelijke kolommen
- `left-golden` - Links groter (2/3 - 1/3)
- `right-golden` - Rechts groter (1/3 - 2/3)
- `row` - Enkele kolom
- `first-row|last-row` - Eerste/laatste rij focus

---

### 2. Advanced Heading (`kadence/advancedheading`)

**Beschrijving:** Geavanceerde koppen met volledige typografie controle.

**Belangrijkste Attributen:**
```json
{
  "content": "Jouw Titel Hier",
  "level": 2,
  "align": "left|center|right",
  "color": "#000000",
  "size": 32,
  "sizeType": "px|em|rem",
  "lineHeight": 1.4,
  "letterSpacing": 0,
  "typography": "font-family-name",
  "fontWeight": "100|200|300|400|500|600|700|800|900",
  "textTransform": "none|uppercase|lowercase|capitalize",
  "margin": [0, 0, 20, 0],
  "padding": [0, 0, 0, 0],
  "htmlTag": "heading|p|span|div"
}
```

**Responsive:**
- `tabSize`, `tabLineHeight` - Tablet formaat
- `mobileSize`, `mobileLineHeight` - Mobiel formaat

---

### 3. Advanced Button (`kadence/advancedbtn`)

**Beschrijving:** Knoppen met iconen, hover effects en meerdere stijlen.

**Belangrijkste Attributen:**
```json
{
  "hAlign": "left|center|right",
  "btnCount": 1,
  "btns": [
    {
      "text": "Klik Hier",
      "link": "https://example.com",
      "target": "_self|_blank",
      "size": "small|medium|large|custom",
      "sizePreset": "small|medium|large",
      "paddingLR": 24,
      "paddingBT": 12,
      "color": "#ffffff",
      "background": "#0066cc",
      "colorHover": "#ffffff",
      "backgroundHover": "#0052a3",
      "border": "#0066cc",
      "borderHover": "#0052a3",
      "borderRadius": 4,
      "borderWidth": 0,
      "icon": "fe_arrowRight",
      "iconSide": "left|right",
      "width": ["auto", "", ""],
      "btnStyle": "fill|outline|clear"
    }
  ],
  "typography": "font-family",
  "fontWeight": "700",
  "letterSpacing": 0.5
}
```

---

### 4. Info Box (`kadence/infobox`)

**Beschrijving:** Feature boxes met icoon, titel, beschrijving en CTA. Perfect voor services/features.

**Belangrijkste Attributen:**
```json
{
  "title": "Feature Titel",
  "contentText": "Beschrijving van de feature...",
  "learnMore": "Lees Meer",
  "link": "https://example.com",
  "linkProperty": "box|learnmore",
  "target": "_self|_blank",
  "hAlign": "left|center|right",
  "mediaType": "icon|image|number|none",
  "mediaAlign": "top|left|right",
  "mediaIcon": [
    {
      "icon": "fe_heart",
      "size": 50,
      "color": "#0066cc",
      "hoverColor": "#0052a3"
    }
  ],
  "mediaImage": [
    {
      "url": "image-url.jpg",
      "width": 200,
      "height": 200
    }
  ],
  "containerBackground": "#f5f5f5",
  "containerPadding": [30, 30, 30, 30],
  "containerBorderRadius": 8,
  "displayTitle": true,
  "displayText": true,
  "displayLearnMore": true,
  "displayShadow": true,
  "shadow": {
    "blur": 14,
    "spread": 0,
    "opacity": 0.2
  }
}
```

---

### 5. Accordion (`kadence/accordion`)

**Beschrijving:** Inklapbare FAQ/content panelen.

**Belangrijkste Attributen:**
```json
{
  "paneCount": 3,
  "openPane": 0,
  "startCollapsed": false,
  "showIcon": true,
  "iconStyle": "basic|arrow|caret|plus",
  "iconSide": "left|right",
  "titleAlignment": "left|center|right",
  "titleStyles": [
    {
      "size": 18,
      "color": "#333333",
      "background": "#f5f5f5",
      "padding": [15, 20, 15, 20],
      "borderRadius": [4, 4, 0, 0]
    }
  ],
  "contentBgColor": "#ffffff",
  "contentPadding": [20, 20, 20, 20],
  "faqSchema": true
}
```

**Inner Block:** Gebruik `kadence/pane` voor elk accordion item.

---

### 6. Testimonials (`kadence/testimonials`)

**Beschrijving:** Getuigenissen in carousel of grid formaat.

**Belangrijkste Attributen:**
```json
{
  "testimonials": [
    {
      "content": "Geweldige service!",
      "name": "Jan Jansen",
      "title": "CEO, Bedrijf",
      "rating": 5,
      "media": {
        "url": "avatar.jpg"
      }
    }
  ],
  "style": "basic|card|bubble",
  "layout": "grid|carousel",
  "columns": [3, 2, 1],
  "displayTitle": true,
  "displayRating": true,
  "displayMedia": true,
  "titleFont": {
    "size": 16,
    "weight": "600"
  },
  "contentFont": {
    "size": 15,
    "style": "italic"
  }
}
```

---

### 7. Advanced Gallery (`kadence/advancedgallery`)

**Beschrijving:** Foto galerijen met meerdere layouts.

**Belangrijkste Attributen:**
```json
{
  "images": [
    {
      "url": "image1.jpg",
      "thumbUrl": "thumb1.jpg",
      "alt": "Beschrijving",
      "caption": "Foto caption",
      "link": "https://..."
    }
  ],
  "type": "masonry|grid|carousel|slider|tiles|thumbslider",
  "columns": [3, 2, 1],
  "gutter": [20, 15, 10],
  "lightbox": "none|magnific|colorbox",
  "imageRatio": "land32|land43|square|port34|port23|custom",
  "carouselSettings": {
    "autoPlay": true,
    "speed": 3000,
    "slidesToShow": 3
  },
  "captionStyle": "none|overlay|below",
  "imageRadius": 8,
  "shadow": true
}
```

---

### 8. Posts (`kadence/posts`)

**Beschrijving:** Blog posts weergeven in grid/list/carousel.

**Belangrijkste Attributen:**
```json
{
  "postType": "post|page|custom",
  "categories": [],
  "tags": [],
  "postsToShow": 6,
  "order": "desc|asc",
  "orderBy": "date|title|rand",
  "layout": "grid|carousel|list",
  "columns": [3, 2, 1],
  "displayTitle": true,
  "displayExcerpt": true,
  "displayDate": true,
  "displayAuthor": true,
  "displayImage": true,
  "excerptLength": 40,
  "readMoreText": "Lees Meer",
  "imageRatio": "land43|land32|square"
}
```

---

### 9. Countdown (`kadence/countdown`)

**Beschrijving:** Afteltimer voor events/aanbiedingen.

**Belangrijkste Attributen:**
```json
{
  "date": "2025-12-31T23:59:59",
  "timezone": "site|user",
  "action": "none|hide|message|redirect",
  "expireMessage": "Verlopen!",
  "redirectURL": "https://...",
  "layout": "inline|block",
  "displayUnits": {
    "days": true,
    "hours": true,
    "minutes": true,
    "seconds": true
  },
  "labels": {
    "days": "Dagen",
    "hours": "Uren",
    "minutes": "Minuten",
    "seconds": "Seconden"
  },
  "numberFont": {
    "size": 48,
    "color": "#000000",
    "weight": "700"
  },
  "labelFont": {
    "size": 14,
    "color": "#666666"
  },
  "background": "#f5f5f5",
  "borderRadius": 8
}
```

---

### 10. Icon (`kadence/icon`)

**Beschrijving:** SVG iconen uit 1500+ collectie.

**Populaire Icon Sets:**
- `fe_` - Feather Icons (fe_heart, fe_star, fe_check, fe_arrow-right)
- `fas_` - Font Awesome Solid
- `fab_` - Font Awesome Brands
- `ic_` - Ionicons

**Belangrijkste Attributen:**
```json
{
  "icon": "fe_heart",
  "size": 50,
  "color": "#0066cc",
  "hoverColor": "#0052a3",
  "background": "#f5f5f5",
  "backgroundHover": "#e0e0e0",
  "padding": 20,
  "borderRadius": 50,
  "link": "https://...",
  "target": "_self|_blank"
}
```

---

### 11. Icon List (`kadence/iconlist`)

**Beschrijving:** Gestileerde lijsten met iconen.

**Belangrijkste Attributen:**
```json
{
  "items": [
    {
      "text": "Item tekst",
      "icon": "fe_check",
      "link": ""
    }
  ],
  "listStyles": [
    {
      "size": 20,
      "color": "#0066cc"
    }
  ],
  "columns": 1,
  "listGap": 12,
  "iconSide": "left|right"
}
```

---

### 12. Spacer/Divider (`kadence/spacer`)

**Beschrijving:** Verticale ruimte of horizontale lijn.

**Belangrijkste Attributen:**
```json
{
  "spacerHeight": 50,
  "tabletSpacerHeight": 30,
  "mobileSpacerHeight": 20,
  "divider": true,
  "dividerStyle": "solid|dashed|dotted|double",
  "dividerColor": "#cccccc",
  "dividerHeight": 1,
  "dividerWidth": 100,
  "dividerWidthUnit": "%|px"
}
```

---

### 13. Google Maps (`kadence/googlemaps`)

**Beschrijving:** Google Maps embed.

**Belangrijkste Attributen:**
```json
{
  "location": "Amsterdam, Nederland",
  "zoom": 14,
  "mapType": "roadmap|satellite|hybrid|terrain",
  "height": 450,
  "apiType": "embed|javascript",
  "showMarker": true,
  "mapStyle": "standard|silver|retro|dark|night|aubergine"
}
```

---

### 14. Advanced Form (`kadence/advanced-form`)

**Beschrijving:** Formulieren met field validatie en email/actions.

**Belangrijkste Attributen:**
```json
{
  "formID": "unique-form-id",
  "fields": [
    {
      "type": "text|email|textarea|select|checkbox|radio|phone|date",
      "label": "Naam",
      "placeholder": "Uw naam...",
      "required": true,
      "width": "100|50|33"
    }
  ],
  "submitLabel": "Versturen",
  "actions": ["email"],
  "emailTo": "info@example.com",
  "emailSubject": "Nieuw formulier",
  "successMessage": "Bedankt voor uw bericht!",
  "successAction": "message|redirect",
  "redirectUrl": "https://...",
  "style": "default|underline|boxed",
  "labelStyle": "default|floating",
  "submitBackground": "#0066cc",
  "submitColor": "#ffffff"
}
```

---

## Veelgebruikte Patronen

### Hero Sectie
```
kadence/rowlayout (full-width, achtergrond afbeelding, overlay)
  └── kadence/column
        ├── kadence/advancedheading (H1, wit, groot)
        ├── kadence/advancedheading (H2/P, wit, subtitel)
        └── kadence/advancedbtn (CTA knop)
```

### Services Grid
```
kadence/rowlayout (3 kolommen)
  ├── kadence/column
  │     └── kadence/infobox (icoon, titel, tekst)
  ├── kadence/column
  │     └── kadence/infobox
  └── kadence/column
        └── kadence/infobox
```

### FAQ Sectie
```
kadence/rowlayout
  └── kadence/column
        ├── kadence/advancedheading (Veelgestelde Vragen)
        └── kadence/accordion (faqSchema: true)
```

### Testimonials Sectie
```
kadence/rowlayout (achtergrondkleur)
  └── kadence/column
        ├── kadence/advancedheading (Wat klanten zeggen)
        └── kadence/testimonials (carousel, 3 kolommen)
```

### Contact Sectie
```
kadence/rowlayout (2 kolommen)
  ├── kadence/column
  │     ├── kadence/advancedheading
  │     ├── kadence/iconlist (contact info)
  │     └── kadence/googlemaps
  └── kadence/column
        └── kadence/advanced-form
```

### Blog/Nieuws Sectie
```
kadence/rowlayout
  └── kadence/column
        ├── kadence/advancedheading (Laatste Nieuws)
        ├── kadence/posts (grid, 3 posts)
        └── kadence/advancedbtn (Alle artikelen)
```

---

## Responsive Breakpoints

| Device | Breedte | Prefix/Array Index |
|--------|---------|-------------------|
| Desktop | > 1024px | [0] of geen prefix |
| Tablet | 768-1024px | [1] of `tab` prefix |
| Mobile | < 768px | [2] of `mobile` prefix |

**Voorbeeld:**
```json
{
  "columns": [3, 2, 1],
  "padding": ["30px", "20px", "15px"],
  "fontSize": [32, 28, 24]
}
```

---

## Kleur Conventies

Bij het genereren van Kadence content, gebruik consistente kleuren:

| Element | Conventie |
|---------|-----------|
| Primary | Brand hoofdkleur |
| Secondary | Accent kleur |
| Dark | Tekst/headings (#1a1a1a) |
| Light | Achtergronden (#f5f5f5) |
| White | #ffffff |
| Border | Zachte grijs (#e0e0e0) |

---

## Best Practices voor LLM Generatie

1. **Begin altijd met Row Layout** als container
2. **Gebruik semantische heading levels** (H1 → H2 → H3)
3. **Responsive arrays** voor alle sizing [desktop, tablet, mobile]
4. **Consistente spacing** met Kadence preset sizes (xs, sm, md, lg, xl)
5. **Max 3 kolommen** voor overzichtelijkheid
6. **InfoBox voor features** in plaats van losse iconen + tekst
7. **faqSchema: true** bij Accordion voor SEO
8. **Altijd alt tekst** bij afbeeldingen

---

## Bronnen

- [GitHub Repository](https://github.com/stellarwp/kadence-blocks)
- [Kadence Help Center](https://www.kadencewp.com/help-center/knowledge-base/kadence-blocks/)
- [Block Tutorials](https://www.kadencewp.com/help-center/knowledge-base/kadence-blocks/block-tutorials/)
