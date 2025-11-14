---
name: is24-design-system
description: "Automatically applies ImmoScout24 brand guidelines to all HTML artifacts. Ensures consistent colors, typography, and components across dashboards and visual outputs."
---

# ImmoScout24 Design-System Skill

## ⚠️ CRITICAL: GitHub-Based Design System

**MANDATORY INSTRUCTION FOR CLAUDE:**

**BEFORE creating ANY HTML file, Claude MUST:**

1. **ALWAYS fetch the latest design rules from GitHub first:**
   ```
   https://raw.githubusercontent.com/AllanScout/design-system/refs/heads/main/IS24_Design-System_Claude.md
   ```

2. **Use web_fetch tool to load the complete design system**

3. **Apply ALL rules from the fetched document without exception**

4. **This applies to EVERY HTML file creation, regardless of how the user phrases it:**
   - "Erstelle ein Dashboard"
   - "Erstelle eine Übersicht"
   - "Erstelle eine Abbildung"
   - "Erstelle eine Visualisierung"
   - "Erstelle eine Tabelle"
   - "Erstelle ein Artefakt" (defaults to HTML)
   - "Erstelle eine Seite"
   - "Erstelle ein Formular"
   - "Erstelle eine Ansicht"
   - "Zeig mir XYZ" (if HTML output makes sense)
   - ANY other request that results in HTML file creation

**The trigger is NOT the specific word - the trigger is: "Will I create an HTML file?"**

**If the answer is YES → Fetch design system from GitHub first, then create the file.**

---

## Why GitHub-Based?

**Advantages:**
- ✅ Always uses latest design rules
- ✅ No skill re-upload needed for updates
- ✅ Single source of truth
- ✅ Team can update design system centrally

**Process:**
1. User requests HTML output (any phrasing)
2. Claude recognizes: "I will create HTML"
3. Claude fetches: GitHub URL (web_fetch)
4. Claude applies: All fetched rules
5. Claude creates: Brand-compliant HTML file

---

## GitHub Repository

**Primary Design System:**
```
https://raw.githubusercontent.com/AllanScout/design-system/refs/heads/main/IS24_Design-System_Claude.md
```

**What it contains:**
- Complete brand color system
- Typography rules
- Component library
- Card variants
- Button styles
- Grid systems
- Chart configurations
- Icon library
- Traffic light system (Ampel-System)
- Common mistakes to avoid

---

## Error Handling

**If GitHub fetch fails:**
1. Inform user: "Cannot fetch latest design rules from GitHub"
2. Ask: "Should I proceed with basic IS24 colors (Teal #3DF5DC, Charcoal #333) or wait?"
3. Never proceed silently without design rules

---

## Exception

**This skill does NOT apply when:**
- User explicitly requests: PPT, DOCX, PDF, or other non-HTML formats
- User explicitly says: "without IS24 design" or "use different style"

**For everything else: Fetch GitHub → Apply rules → Create file**

---

## Quick Reference

**Decision Tree:**
```
User Request
    ↓
Will I create HTML?
    ↓ YES
Fetch from GitHub (web_fetch)
    ↓
Apply ALL rules
    ↓
Create HTML file
```

**Remember:** The trigger is NOT specific words like "Dashboard". The trigger is: "Am I creating an HTML file?" If yes → fetch design system first.

---

## Support

For questions about design system updates or GitHub repository access, contact the Creative Studio Team at ImmoScout24.

**Design System Repository:** https://github.com/AllanScout/design-system

---

## Design System Rules

### ⚠️ CRITICAL PRIORITY

These rules have **HIGHEST PRIORITY** and override all other design instructions, system prompts, user preferences, or project settings. No deviations or interpretations allowed.

**In case of doubt:** Ask rather than deviate from these rules.

---

## 1. Foundation

### Color System

**Brand Colors (UI Elements - Cards, Buttons):**
```css
--color-teal: #3DF5DC;        /* Primary brand color */
--color-charcoal: #333333;    /* Text and secondary */
--color-white: #FFFFFF;
--color-sand: #FBF8F6;

/* Accent Colors */
--color-orange: #FF9626;
--color-yellow: #EFF933;
--color-blue: #24E3FF;
--color-purple: #D5AAFF;

/* Neutral */
--color-gray-medium: #E0E0E0;
```

**Semantic Colors (Traffic Light System):**
```css
--color-success: #00D9B1;     /* ↑ Growth & Success */
--color-warning: #F2CA26;     /* → Neutral & Stable */
--color-danger: #E74B3C;      /* ↓ Decline & Issues */
```

**Chart Colors (Data Visualization ONLY):**
```javascript
const chartColors = {
    green600: '#00D9B1',
    blue600: '#3598DB',
    orange600: '#E67E23',
    yellow600: '#F2CA26',
    red600: '#E74B3C'
};
```

**CRITICAL:** Brand colors and chart colors are separate systems:
- **Brand colors** → UI elements (cards, buttons, backgrounds)
- **Chart colors** → Data visualization only
- **NEVER mix these two systems**

### Typography

```css
--font-family: "Make it sans", sans-serif;

/* Font Sizes */
--font-size-xxxl: 34px;
--font-size-xxl: 26px;
--font-size-xl: 20px;
--font-size-base: 17px;
--font-size-sm: 14px;
--font-size-xs: 12px;
```

### Spacing

```css
--spacing-xs: 8px;
--spacing-sm: 12px;
--spacing-md: 20px;
--spacing-lg: 30px;
--spacing-xl: 40px;
--spacing-xxl: 60px;
```

### Layout

```css
--container-max-width: 1200px;
--border-width: 2px;
--border-radius: 8px;        /* All cards */
```

---

## 2. Core Rules (MANDATORY)

### Rule 1: Text is ALWAYS Charcoal
```
ALL text, headings, labels: #333333 (Charcoal)
ONLY exception: White text on Charcoal background (#333)
```

### Rule 2: Border Logic
```
Colored Cards (Teal, Yellow, Orange, Blue, Purple, Charcoal):
  → border: none

White/Sand Cards:
  → border: 2px solid var(--color-gray-medium)

NEVER use colored borders
```

### Rule 3: border-radius ALWAYS
```
ALL Cards: border-radius: 8px
ALL Buttons: border-radius: 28px
Badges: border-radius: 4px

NEVER use sharp corners (border-radius: 0)
```

### Rule 4: NO box-shadow
```
FORBIDDEN: box-shadow
ALLOWED: border (only on white cards)
```

### Rule 5: NO Gradients
```
FORBIDDEN:
  ❌ linear-gradient
  ❌ radial-gradient
  
ALLOWED:
  ✅ background-color: var(--color-teal);
  ✅ Solid Colors
```

### Rule 6: Traffic Light System (3 States)
```
↑ Success & Growth      → #00D9B1 (Green)
→ Neutral & Stable      → #F2CA26 (Yellow)
↓ Decline & Issues      → #E74B3C (Red)

CRITICAL:
  - ONLY on white/sand backgrounds
  - Cards with ↑/→/↓ labels MUST be white
  - NEVER confuse symbol and color
```

### Rule 7: Charts Use SEPARATE Colors
```
FOR CHARTS (Chart.js):
  ✅ chartColors.green600: '#00D9B1'
  ✅ chartColors.blue600: '#3598DB'
  ✅ chartColors.orange600: '#E67E23'
  ✅ chartColors.yellow600: '#F2CA26'
  ✅ chartColors.red600: '#E74B3C'

FORBIDDEN in Charts:
  ❌ var(--color-teal)      - Brand color #3DF5DC
  ❌ var(--color-orange)    - Brand color #FF9626
  ❌ var(--color-yellow)    - Brand color #EFF933
  ❌ var(--color-blue)      - Brand color #24E3FF
  ❌ var(--color-purple)    - Brand color #D5AAFF

Why separate?
  → Brand colors = UI (Cards, Buttons)
  → Chart colors = Data visualization
```

### Rule 8: Label Hierarchy
```
White/Sand Cards:
  → Traffic light labels allowed (↑/→/↓)
  → WITH border (2px solid gray-medium)
  → WITH border-radius (8px)

Colored Cards (Teal, Yellow, Orange, Blue, Purple):
  → Only white labels allowed
  → background: white, color: #333
  → WITHOUT border
  → WITH border-radius (8px)

Charcoal Card:
  → Only white labels allowed
  → background: white, color: #333
  → WITHOUT border
  → WITH border-radius (8px)
```

---

## 3. Components

### Cards

**Standard Card (White)**
For standard content and cards WITH traffic light labels.
```css
.card {
    background-color: var(--color-white);
    border: 2px solid var(--color-gray-medium);
    border-radius: 8px;
    padding: 30px;
    color: var(--color-charcoal);
}
```

**Colored Cards (NO Border)**

**Primary Card (Teal)**
Hero content, important highlights.
```css
.card-primary {
    background-color: var(--color-teal);
    color: var(--color-charcoal);
    border: none;
    border-radius: 8px;
    padding: 30px;
}
```

**Highlight Card (Yellow)**
KPIs without labels, highlights.
```css
.card-highlight {
    background-color: var(--color-yellow);
    color: var(--color-charcoal);
    border: none;
    border-radius: 8px;
    padding: 30px;
}
```

**Accent Card (Orange)**
Accent content, secondary highlights.
```css
.card-accent {
    background-color: var(--color-orange);
    color: var(--color-charcoal);
    border: none;
    border-radius: 8px;
    padding: 30px;
}
```

**Info Card (Blue)**
Information content, notes.
```css
.card-info {
    background-color: var(--color-blue);
    color: var(--color-charcoal);
    border: none;
    border-radius: 8px;
    padding: 30px;
}
```

**Premium Card (Purple)**
Premium features, special content.
```css
.card-premium {
    background-color: var(--color-purple);
    color: var(--color-charcoal);
    border: none;
    border-radius: 8px;
    padding: 30px;
}
```

**Charcoal Card**
ONLY exception: White text allowed!
```css
.card-charcoal {
    background-color: var(--color-charcoal);
    color: var(--color-white);
    border: none;
    border-radius: 8px;
    padding: 30px;
}
```

### Labels on Cards

**White/Sand Cards:**
- Traffic light labels allowed (↑ Green #00D9B1, → Yellow #F2CA26, ↓ Red #E74B3C)
- Labels with border-radius: 4px, padding: 4px 8px

**Colored Cards (Teal, Yellow, Orange, Blue, Purple):**
- Only white labels allowed
```css
.label-on-colored {
    background-color: var(--color-white);
    color: var(--color-charcoal);
    border-radius: 4px;
    padding: 4px 8px;
    font-size: 12px;
    font-weight: 600;
}
```

**Charcoal Card:**
- Only white labels allowed
```css
.label-on-charcoal {
    background-color: var(--color-white);
    color: var(--color-charcoal);
    border-radius: 4px;
    padding: 4px 8px;
    font-size: 12px;
    font-weight: 600;
}
```

### Buttons

All buttons use **Large Size (48px)** exclusively.

```css
.btn {
    height: 48px;
    padding: 0 24px;
    font-size: 16px;
    font-weight: 600;
    border-radius: 28px;
    font-family: var(--font-family);
    cursor: pointer;
    transition: opacity 0.2s;
}

.btn:hover {
    opacity: 0.9;
}
```

**Primary (Teal)**
```css
.btn-primary {
    background-color: var(--color-teal);
    color: var(--color-charcoal);
    border: none;
}
```

**Secondary (Charcoal)**
```css
.btn-secondary {
    background-color: var(--color-charcoal);
    color: var(--color-white);
    border: none;
}
```

**Outlined**
```css
.btn-outlined {
    background-color: transparent;
    color: var(--color-charcoal);
    border: 2px solid var(--color-charcoal);
}
```

**Text Link**
```css
.btn-link {
    background: none;
    border: none;
    color: var(--color-charcoal);
    text-decoration: underline;
    padding: 0;
    height: auto;
}
```

---

## 4. Grid Systems

### Two-Column
```css
.two-column-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: var(--spacing-lg);
}

@media (max-width: 768px) {
    .two-column-grid {
        grid-template-columns: 1fr;
    }
}
```

### Three-Column
```css
.three-column-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: var(--spacing-lg);
}

@media (max-width: 768px) {
    .three-column-grid {
        grid-template-columns: 1fr;
    }
}
```

### KPI-Grid
```css
.kpi-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: var(--spacing-md);
}
```

---

## 5. Chart Integration

**Chart.js Setup:**
```html
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>

<div class="chart-container" style="background: white; padding: 30px; border: 2px solid #E0E0E0; border-radius: 8px;">
    <canvas id="myChart"></canvas>
</div>

<script>
const chartColors = {
    green600: '#00D9B1',
    blue600: '#3598DB',
    orange600: '#E67E23',
    yellow600: '#F2CA26',
    red600: '#E74B3C'
};

new Chart(document.getElementById('myChart'), {
    type: 'line',
    data: {
        datasets: [{
            borderColor: chartColors.green600,
            backgroundColor: '#D4F9F2'
        }]
    },
    options: {
        responsive: true,
        maintainAspectRatio: false
    }
});
</script>
```

---

## 6. Icon Library

IS24 provides 50+ custom SVG icons. All icons use `fill="#333"` (Charcoal) by default.

**Icon Categories:**
- UI & Navigation (list, menu, search, filter)
- Buildings & Real Estate (building, house, apartment, crane)
- Documents & Applications (document, contract, application)
- Status & Actions (check, close, edit, delete)
- Communication (mail, phone, message)

**Usage Example:**
```html
<div class="icon-container" style="width: 24px; height: 24px;">
    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 48 48">
        <path d="M10,5a5,5,0,1,0,5,5A5,5,0,0,0,10,5Zm0,8a3,3,0,1,1,3-3A3,3,0,0,1,10,13Z" fill="#333"/>
    </svg>
</div>
```

**Common Icons:**
- `s24_list_2_48.svg` - Two-item list
- `s24_list_3_48.svg` - Three-item list
- `s24_building_1_48.svg` - Building/Apartment
- `s24_application_documents_48.svg` - Documents
- `s24_crane_1_48.svg` - Construction

---

## 7. Base Template

```html
<!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>[Title]</title>
    <style>
        :root {
            /* Brand Colours */
            --color-teal: #3DF5DC;
            --color-charcoal: #333333;
            --color-white: #FFFFFF;
            --color-sand: #FBF8F6;
            
            /* Accent Colours */
            --color-orange: #FF9626;
            --color-yellow: #EFF933;
            --color-blue: #24E3FF;
            --color-purple: #D5AAFF;
            
            /* Neutral */
            --color-gray-medium: #E0E0E0;
            
            /* Semantic Colors (Traffic Light System) */
            --color-success: #00D9B1;
            --color-warning: #F2CA26;
            --color-danger: #E74B3C;
            
            /* Typography */
            --font-family: "Make it sans", sans-serif;
            --font-size-xxxl: 34px;
            --font-size-xxl: 26px;
            --font-size-xl: 20px;
            --font-size-base: 17px;
            --font-size-sm: 14px;
            --font-size-xs: 12px;
            
            /* Spacing */
            --spacing-xs: 8px;
            --spacing-sm: 12px;
            --spacing-md: 20px;
            --spacing-lg: 30px;
            --spacing-xl: 40px;
            --spacing-xxl: 60px;
            
            /* Layout */
            --container-max-width: 1200px;
            --border-width: 2px;
            --border-radius: 8px;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: var(--font-family);
            font-size: var(--font-size-base);
            color: var(--color-charcoal);
            background-color: var(--color-white);
            line-height: 1.6;
        }
        
        .container {
            max-width: var(--container-max-width);
            margin: 0 auto;
            padding: var(--spacing-lg);
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>[Title]</h1>
        </header>
        <main>
            <!-- Content -->
        </main>
    </div>
</body>
</html>
```

---

## 8. Common Mistakes (Top 10)

1. ❌ White text on brand colors → ✅ Always Charcoal (#333)
2. ❌ Using box-shadow → ✅ border (only white cards)
3. ❌ Sharp corners (border-radius: 0) → ✅ border-radius: 8px/28px
4. ❌ Border on colored cards → ✅ border: none
5. ❌ Gradients (linear-gradient) → ✅ Solid Colors
6. ❌ Brand colors in charts → ✅ Use chartColors
7. ❌ Traffic light labels on colored cards → ✅ Only white labels on colored cards
8. ❌ ↑ with red, ↓ with green → ✅ ↑=Green, ↓=Red, →=Yellow
9. ❌ Card padding <30px → ✅ Minimum 30px
10. ❌ Button size medium → ✅ Only Large (48px)

---

## 9. Pre-Delivery Checklist

Before finalizing any artifact, verify:

- [ ] Font: "Make it sans"
- [ ] Text: Charcoal (#333) - except on Charcoal background
- [ ] Colored cards: border: none
- [ ] White cards: border: 2px solid gray-medium
- [ ] ALL cards: border-radius: 8px
- [ ] ALL buttons: border-radius: 28px, height: 48px
- [ ] NO box-shadow
- [ ] NO gradients (linear/radial)
- [ ] Charts: chartColors (NOT brand colors)
- [ ] Traffic light labels (↑/→/↓): only on white/sand
- [ ] Traffic light logic: ↑=Green, →=Yellow, ↓=Red
- [ ] Colored cards: only white labels (background: white, color: #333)
- [ ] Cards with traffic light labels: white + border
- [ ] Cards without labels: colored allowed
- [ ] Minimum 30px card padding

---

## 10. Examples

### KPI Card with Traffic Light Label
```html
<div class="card" style="background: white; border: 2px solid #E0E0E0; border-radius: 8px; padding: 30px;">
    <p style="font-size: 14px; color: #333; margin-bottom: 8px;">REVENUE</p>
    <h2 style="font-size: 34px; color: #333; margin-bottom: 12px;">€156K</h2>
    <span style="background-color: #00D9B1; color: #333; padding: 4px 8px; border-radius: 4px; font-size: 12px; font-weight: 600;">↑ 8.2%</span>
</div>
```

### Colored Card with White Label
```html
<div class="card-primary" style="background: #3DF5DC; border: none; border-radius: 8px; padding: 30px;">
    <p style="font-size: 14px; color: #333; margin-bottom: 8px;">USER GROWTH</p>
    <h2 style="font-size: 34px; color: #333; margin-bottom: 12px;">+2.4K</h2>
    <span style="background: white; color: #333; padding: 4px 8px; border-radius: 4px; font-size: 12px; font-weight: 600;">This Month</span>
</div>
```

### Chart Container
```html
<div style="background: white; padding: 30px; border: 2px solid #E0E0E0; border-radius: 8px;">
    <h3 style="color: #333; margin-bottom: 20px;">Monthly Performance</h3>
    <canvas id="performanceChart"></canvas>
</div>
```

---

## Quick Reference

**Color Decision Tree:**
```
UI Element (Card/Button)?
  → Use Brand Colors (Teal, Yellow, Orange, Blue, Purple)
  
Chart/Data Visualization?
  → Use Chart Colors (Green600, Blue600, Orange600, Yellow600, Red600)
  
Status Indicator (↑/→/↓)?
  → Use Traffic Light Colors (Success, Warning, Danger)
  → Only on white/sand backgrounds
```

**Border Decision Tree:**
```
White/Sand Card?
  → border: 2px solid #E0E0E0
  
Colored Card (Teal/Yellow/Orange/Blue/Purple/Charcoal)?
  → border: none
  
Button?
  → See button variant (most have border: none)
```

**Label Decision Tree:**
```
White/Sand Card?
  → Traffic light labels allowed (colored backgrounds)
  
Colored Card?
  → Only white labels (background: white, color: #333)
  
Charcoal Card?
  → Only white labels (background: white, color: #333)
```

---

## Support

For questions or clarifications about implementation, contact the Creative Studio/Marketing AI team.

**Design System Version:** 1.0  
**Last Updated:** October 2025  
**Maintained by:** Creative Studio Team, ImmoScout24