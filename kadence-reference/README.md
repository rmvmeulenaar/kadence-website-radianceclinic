# Kadence Blocks Reference

Deze map bevat de complete Kadence Blocks broncode en documentatie voor LLM gebruik.

## Structuur

```
kadence-reference/
├── kadence-blocks/          # Volledige GitHub repo clone
│   ├── src/blocks/          # Block broncode + block.json files
│   ├── includes/            # PHP classes
│   └── ...
├── docs/
│   └── BLOCKS-DOCUMENTATION.md  # Samengevatte documentatie
└── README.md
```

## Hoe te Gebruiken (voor LLM)

### 1. Block Specificaties Vinden
Elke block heeft een `block.json` bestand met alle attributen:
```
kadence-reference/kadence-blocks/src/blocks/{block-name}/block.json
```

### 2. Beschikbare Blocks
| Block | Pad |
|-------|-----|
| Row Layout | `src/blocks/rowlayout/` |
| Advanced Heading | `src/blocks/advancedheading/` |
| Advanced Button | `src/blocks/advancedbtn/` |
| Single Button | `src/blocks/singlebtn/` |
| Info Box | `src/blocks/infobox/` |
| Accordion | `src/blocks/accordion/` |
| Tabs | `src/blocks/tabs/` |
| Testimonials | `src/blocks/testimonials/` |
| Testimonial (single) | `src/blocks/testimonial/` |
| Gallery | `src/blocks/advancedgallery/` |
| Image | `src/blocks/image/` |
| Icon | `src/blocks/icon/` |
| Icon List | `src/blocks/iconlist/` |
| Countdown | `src/blocks/countdown/` |
| Count Up | `src/blocks/countup/` |
| Progress Bar | `src/blocks/progress-bar/` |
| Spacer | `src/blocks/spacer/` |
| Table of Contents | `src/blocks/tableofcontents/` |
| Posts | `src/blocks/posts/` |
| Google Maps | `src/blocks/googlemaps/` |
| Lottie | `src/blocks/lottie/` |
| Show More | `src/blocks/show-more/` |
| Form | `src/blocks/form/` |
| Advanced Form | `src/blocks/advanced-form/` |
| Column | `src/blocks/column/` |
| Header | `src/blocks/header/` |
| Navigation | `src/blocks/navigation/` |
| Search | `src/blocks/search/` |
| Video Popup | `src/blocks/videopopup/` |

### 3. Block ID Format
```
kadence/{block-name}
```
Voorbeelden:
- `kadence/rowlayout`
- `kadence/advancedheading`
- `kadence/infobox`

### 4. Responsive Arrays
Alle responsive attributen gebruiken [desktop, tablet, mobile] arrays:
```json
{
  "size": ["32", "28", "24"],
  "columns": [3, 2, 1]
}
```

## Documentatie Bronnen

### Lokaal (in deze repo)
- `docs/BLOCKS-DOCUMENTATION.md` - Complete block documentatie

### Online
- [Help Center](https://www.kadencewp.com/help-center/knowledge-base/kadence-blocks/)
- [Block Tutorials](https://www.kadencewp.com/help-center/knowledge-base/kadence-blocks/block-tutorials/)
- [Pro Plugin Docs](https://www.kadencewp.com/help-center/docs/kadence-blocks/kadence-blocks-pro-plugin/)
- [GitHub Issues](https://github.com/stellarwp/kadence-blocks/issues)

## Veelgebruikte Patronen

### Hero Sectie
```
kadence/rowlayout
  └── kadence/column
        ├── kadence/advancedheading (H1)
        ├── kadence/advancedheading (subtitle)
        └── kadence/advancedbtn
```

### Services Grid
```
kadence/rowlayout (3 kolommen)
  ├── kadence/column → kadence/infobox
  ├── kadence/column → kadence/infobox
  └── kadence/column → kadence/infobox
```

### FAQ Sectie
```
kadence/rowlayout
  └── kadence/column
        ├── kadence/advancedheading
        └── kadence/accordion (faqSchema: true)
```

## Updates
Om de kadence-blocks repo te updaten:
```bash
cd kadence-reference/kadence-blocks
git pull origin master
```
