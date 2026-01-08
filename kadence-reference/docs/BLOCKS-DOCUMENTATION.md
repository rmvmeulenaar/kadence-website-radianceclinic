# Kadence Blocks - Official Documentation

> Bron: [Kadence WP Help Center](https://www.kadencewp.com/help-center/knowledge-base/kadence-blocks/)

---

## Block Documentation Links

| Block | Documentatie URL |
|-------|------------------|
| Row Layout | https://www.kadencewp.com/help-center/docs/kadence-blocks/row-layout-block/ |
| Text (Adv) | https://www.kadencewp.com/help-center/docs/kadence-blocks/advanced-heading-block/ |
| Buttons (Adv) | https://www.kadencewp.com/help-center/docs/kadence-blocks/advanced-buttons/ |
| Info Box | https://www.kadencewp.com/help-center/docs/kadence-blocks/info-box-block/ |
| Testimonial | https://www.kadencewp.com/help-center/docs/kadence-blocks/testimonial-block/ |
| Gallery (Adv) | https://www.kadencewp.com/help-center/docs/kadence-blocks/advanced-gallery-block/ |
| Accordion | https://www.kadencewp.com/help-center/docs/kadence-blocks/accordion-block/ |
| Section | https://www.kadencewp.com/help-center/docs/kadence-blocks/section-block/ |
| Modal | https://www.kadencewp.com/help-center/docs/kadence-blocks/modal-block/ |
| Navigation (Adv) | https://www.kadencewp.com/help-center/docs/kadence-blocks/the-kadence-navigation-adv-block/ |
| Block Controls | https://www.kadencewp.com/help-center/docs/kadence-blocks/the-kadence-block-controls/ |
| Custom CSS | https://www.kadencewp.com/help-center/docs/kadence-blocks/applying-block-level-custom-css-in-kadence-blocks/ |
| Count Up | https://www.kadencewp.com/help-center/docs/kadence-blocks/count-up-block/ |
| Equal Heights | https://www.kadencewp.com/help-center/docs/kadence-blocks/set-equal-column-heights-with-the-row-layout-block/ |
| Custom Widths | https://www.kadencewp.com/help-center/docs/kadence-blocks/setting-custom-widths-in-multi-column-row-layout-blocks/ |

---

## Row Layout Block

### Overview
De Row Layout Block is de basis container voor alle pagina layouts in Kadence.

### Key Features
- Responsive grid systems met aanpasbare kolom configuraties
- Mobile-first design met breakpoint-specifieke aanpassingen (desktop, tablet, mobile)
- Flexibele spacing met CSS custom properties voor gaps en padding
- Content alignment opties (center, flex-start, flex-end)
- Multi-kolom layouts (2-6 kolommen die collapseren naar single column op mobile)

### Layout Settings
- **Columns**: Kies 1-6 kolommen
- **Layout**: equal, left-golden (2/3-1/3), right-golden (1/3-2/3), row
- **Collapse Order**: Normal of Reverse voor tablet/mobile
- **Background Settings**: Kleur, afbeelding, video, gradient, overlay

### Responsive Breakpoints
| Device | Breedte |
|--------|---------|
| Desktop | > 1024px |
| Tablet | 768-1024px |
| Mobile | < 768px |

---

## Text (Adv) Block / Advanced Heading

### Overview
Geavanceerde tekst/heading block met uitgebreide typografie opties.

### Key Features
- Typed text effects voor dynamische content
- Highlighted kleur opties voor nadruk
- Geavanceerde typografie controls
- Responsive font sizes

### Attributen
| Attribuut | Type | Default | Beschrijving |
|-----------|------|---------|--------------|
| content | string | - | Tekst inhoud |
| level | number | 2 | Heading niveau (1-6) |
| align | string | - | Text alignment |
| color | string | - | Tekstkleur |
| size | number | - | Font size |
| sizeType | string | px | Unit type |
| lineHeight | number | - | Regelhoogte |
| letterSpacing | number | - | Letter spacing |
| typography | string | "" | Font family |
| fontWeight | string | "" | Font weight |
| markColor | string | #f76a0c | Highlight kleur |
| markBG | string | - | Highlight achtergrond |
| htmlTag | string | heading | Output tag |
| link | string | - | URL voor gelinkte tekst |

---

## Buttons (Adv) Block

### Overview
Geavanceerde buttons met meerdere stijlen, iconen en hover effects.

### Key Features
- Meerdere buttons in één block
- Iconen ondersteuning (links/rechts)
- Hover states en animaties
- Fill, outline, clear stijlen

### Button Object Attributen
```json
{
  "text": "Klik Hier",
  "link": "https://...",
  "target": "_self",
  "style": "fill|outline|clear",
  "sizePreset": "small|standard|large",
  "color": "#ffffff",
  "background": "#0066cc",
  "colorHover": "#ffffff",
  "backgroundHover": "#0052a3",
  "borderRadius": ["4", "4", "4", "4"],
  "icon": "fe_arrowRight",
  "iconSide": "right"
}
```

---

## Info Box Block

### Overview
Feature boxes met icoon, titel, beschrijving en call-to-action.

### Key Features
- Media types: icon, image, number, none
- Media alignment: top, left, right
- Learn More button/link
- Box shadows en hover effects
- SVG icon support (1500+ icons)

### Attributen
| Attribuut | Type | Default | Beschrijving |
|-----------|------|---------|--------------|
| title | string | "Title" | Hoofdtitel |
| contentText | string | Lorem ipsum | Beschrijving |
| learnMore | string | "Learn More" | CTA tekst |
| link | string | "" | Doel URL |
| linkProperty | string | "box" | Link hele box of alleen CTA |
| mediaType | string | "icon" | icon/image/number/none |
| mediaAlign | string | "top" | top/left/right |
| hAlign | string | "center" | Horizontale uitlijning |
| displayTitle | boolean | true | Toon titel |
| displayText | boolean | true | Toon tekst |
| displayLearnMore | boolean | false | Toon CTA |
| displayShadow | boolean | false | Toon schaduw |

### Custom SVG Images
WordPress heeft geen ingebouwde manier om SVG afbeeldingen inline te forceren, maar dit kan met de SVG Support plugin.

---

## Testimonial Block

### Overview
Getuigenissen weergeven in grid of carousel formaat.

### Key Features
- Grid en Carousel layouts
- Rating sterren (1-5)
- Auteur avatar/foto
- Carousel opties: autoplay, speed, loop/rewind

### Testimonial Object
```json
{
  "content": "Geweldige service!",
  "name": "Jan Jansen",
  "title": "CEO, Bedrijf",
  "rating": 5,
  "media": {
    "url": "avatar.jpg"
  }
}
```

### Carousel Opties
- Carousel Type: Infinite Loop of Rewind
- Auto Play: aan/uit
- Slide Transition Speed

---

## Gallery (Adv) Block

### Overview
Krachtige image galleries met meerdere display stijlen.

### Gallery Types
| Type | Beschrijving |
|------|--------------|
| Masonry | Kolommen zonder gelijke rijhoogte |
| Grid | Uniforme afbeeldingshoogtes |
| Carousel | Roterende selectie met navigatie |
| Slider | Full-width slider |
| Tiles | Tile layout |
| Thumbslider | Slider met thumbnails |

### Key Features
- Lightbox ondersteuning (magnific, colorbox)
- Custom links per afbeelding
- Captions (overlay, below, none)
- Image ratio presets
- Dynamic galleries (Pro)

---

## Accordion Block

### Overview
Inklapbare panelen, perfect voor FAQ secties.

### Key Features
- FAQ Schema markup voor SEO
- Start collapsed optie
- Gekoppeld collapse gedrag
- Icon stijlen: basic, arrow, caret, plus
- Icon positie: links of rechts

### Attributen
| Attribuut | Type | Default | Beschrijving |
|-----------|------|---------|--------------|
| paneCount | number | 2 | Aantal panelen |
| openPane | number | 0 | Welk paneel open start |
| startCollapsed | boolean | false | Alles dicht starten |
| showIcon | boolean | true | Toon accordion icon |
| iconStyle | string | "basic" | Icon stijl |
| iconSide | string | "right" | Icon positie |
| faqSchema | boolean | false | FAQ Schema aan |
| titleAlignment | string | "left" | Titel uitlijning |

### FAQ Schema
FAQ schema is structured data dat zoekmachines helpt begrijpen dat je content in Q&A formaat is. Door dit aan te zetten, kan je FAQ pagina's beter vindbaar maken en mogelijk rich snippets krijgen.

---

## Count Up Block

### Overview
Geanimeerde nummer tellers.

### Attributen
| Attribuut | Type | Default | Beschrijving |
|-----------|------|---------|--------------|
| start | number | 0 | Start waarde |
| end | number | 100 | Eind waarde |
| prefix | string | "" | Prefix (bv. "$") |
| suffix | string | "" | Suffix (bv. "%") |
| duration | number | 2.5 | Animatie duur (sec) |
| separator | string | "" | Duizendtal separator |
| decimal | string | "" | Decimaal separator |
| decimalSpaces | number | 2 | Decimalen |
| title | string | "" | Titel onder nummer |

---

## Progress Bar Block

### Overview
Visuele voortgangsbalken met animatie.

### Bar Types
- `line` - Horizontale balk
- `circle` - Cirkel
- `semicircle` - Halve cirkel
- `line-mask` - Balk met masker

### Attributen
| Attribuut | Type | Default | Beschrijving |
|-----------|------|---------|--------------|
| barType | string | "line" | Type balk |
| progressAmount | number | 90 | Huidige waarde |
| progressMax | number | 100 | Maximum waarde |
| label | string | "" | Label tekst |
| labelPosition | string | "above" | Label positie |
| displayPercent | boolean | true | Toon percentage |
| duration | number | 2.0 | Animatie duur |
| easing | string | "easeInOut" | Easing type |
| delayUntilInView | boolean | true | Wacht op viewport |

---

## Custom CSS

### Block-Level CSS Selector
Gebruik `selector` als placeholder voor de huidige block.

### Voorbeelden
```css
/* Info Box full height */
selector .wp-block-kadence-infobox {
  height: 100%;
}

/* Button hover scale */
selector .kb-button:hover {
  transform: scale(1.2);
}

/* Custom heading style */
selector h2 {
  text-decoration: underline;
}
```

---

## Icon Reference

### Icon Prefixes
| Prefix | Set | Voorbeeld |
|--------|-----|-----------|
| `fe_` | Feather Icons | fe_heart, fe_star, fe_check |
| `fas_` | Font Awesome Solid | fas_home, fas_user |
| `fab_` | Font Awesome Brands | fab_facebook, fab_twitter |
| `ic_` | Ionicons | ic_call, ic_mail |

### Populaire Icons
```
fe_heart, fe_star, fe_check, fe_arrow-right, fe_arrow-left
fe_phone, fe_mail, fe_map-pin, fe_clock, fe_calendar
fe_user, fe_users, fe_settings, fe_search, fe_menu
fe_x, fe_plus, fe_minus, fe_edit, fe_trash
fe_facebook, fe_twitter, fe_instagram, fe_linkedin
```

---

## Responsive Design

### Breakpoints
```
Desktop: > 1024px  → [0] index
Tablet:  768-1024px → [1] index
Mobile:  < 768px    → [2] index
```

### Array Syntax
Alle responsive attributen gebruiken arrays met 3 elementen:
```json
{
  "size": [32, 28, 24],
  "columns": [3, 2, 1],
  "padding": ["30px", "20px", "15px"]
}
```

### Voorbeeld
```json
{
  "titleFont": {
    "size": ["32", "28", "24"],
    "lineHeight": ["1.2", "1.3", "1.4"]
  }
}
```
