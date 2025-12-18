# Creating Presentations with constants.ts

This guide explains how to create engaging presentations using the `constants.ts` file in the History Presentation framework.

## File Structure

All presentation content is defined in the `constants.ts` file, which exports an array of `PRESENTATIONS`. Each presentation object contains metadata about the theme, styling, and an array of slides.

## Presentation Configuration

Each presentation object has the following structure:

```typescript
{
  id: number;                    // Unique identifier
  title: string;                 // Full presentation title
  shortTitle: string;            // Shorter title for navigation
  themeGradient: string;         // CSS gradient for background
  accentColor: string;           // Tailwind class for accent color (e.g., "text-blue-400")
  secondaryColor: string;        // Tailwind class for secondary color
  accentColorHex: string;        // Hex value for accent color
  secondaryColorHex: string;     // Hex value for secondary color
  backgroundType: string;        // Type of background: "matrix", "leaves", or "constellation"
  slides: Slide[];               // Array of slide objects
}
```

## Slide Configuration

Each slide object has the following structure:

```typescript
{
  title: string;                 // Slide title
  subtitle: string;              // Slide subtitle
  layout: SlideLayout;           // Type of slide layout
  icon?: IconName;               // Optional icon (see icon list below)
  content: SlideContent;         // Content specific to the slide layout
}
```

## Available Slide Layouts

### 2. Split Layout
Displays text on the left and a list of items on the right.

**Content Structure:**
- `left`: String - Main text content on the left side
- `right`: ContentItem[] - Array of items displayed on the right

**Example:**
```typescript
{
  title: "Climate Change",
  subtitle: "Global Impact",
  layout: "split",
  icon: "Globe",
  content: {
    left: "Climate change refers to long-term shifts in global temperatures and weather patterns.",
    right: [
      { title: "Rising Temperatures", text: "Global average temperatures have increased by 1.1°C", icon: "Thermometer" },
      { title: "Sea Level Rise", text: "Global sea level has risen about 8-9 inches since 1880", icon: "Droplet" }
    ]
  }
}
```

### 3. Center Quote Layout
Displays a large quote in the center with an optional author and tags.

**Content Structure:**
- `quote`: String - The quote text
- `author`: String - Quote author (optional)
- `points`: String[] - Array of tags/keywords (optional)

**Example:**
```typescript
{
  title: "Inspirational Quote",
  subtitle: "Words of Wisdom",
  layout: "center-quote",
  icon: "Quote",
  content: {
    quote: "The greatest threat to our planet is the belief that someone else will save it.",
    author: "Robert Swan",
    points: ["Environment", "Responsibility", "Action"]
  }
}
```

### 4. Balance Layout
Compares pros and cons in two columns.

**Content Structure:**
- `items`: ContentItem[] - Array of items, each with a `side` property set to "left" or "right"

**Example:**
```typescript
{
  title: "Renewable Energy",
  subtitle: "Pros and Cons",
  layout: "balance",
  icon: "Sun",
  content: {
    items: [
      { title: "Clean Energy", text: "No greenhouse gas emissions", side: "left", icon: "CheckCircle" },
      { title: "High Initial Cost", text: "Expensive to set up infrastructure", side: "right", icon: "DollarSign" }
    ]
  }
}
```

### 5. Versus Layout
Compares two options with a sliding scale to show which is favored.

**Content Structure:**
- `items`: ContentItem[2] - Exactly two items with `value` properties (numbers)

**Example:**
```typescript
{
  title: "Energy Sources",
  subtitle: "Future Impact Comparison",
  layout: "versus",
  icon: "Zap",
  content: {
    items: [
      { title: "Fossil Fuels", text: "Traditional energy source", value: "30", bullets: ["Reliable", "Established"] },
      { title: "Renewables", text: "Clean energy alternatives", value: "70", bullets: ["Sustainable", "Growing"] }
    ]
  }
}
```

### 6. Stats Layout
Displays statistics with large numbers and descriptive text.

**Content Structure:**
- `items`: ContentItem[] - Array of items, each with a `value` property

**Example:**
```typescript
{
  title: "Environmental Impact",
  subtitle: "Key Statistics",
  layout: "stats",
  icon: "Activity",
  content: {
    items: [
      { title: "CO2 Increase", text: "Since pre-industrial times", value: "48%", icon: "TrendingUp" },
      { title: "Species at Risk", text: "Threatened with extinction", value: "1M", icon: "Heart" },
      { title: "Temperature Rise", text: "Projected by 2100", value: "3.2°C", icon: "Thermometer" }
    ]
  }
}
```

### 7. Timeline Layout
Shows a sequence of events or steps in a horizontal timeline.

**Content Structure:**
- `steps`: ContentItem[] - Array of items representing sequential steps

**Example:**
```typescript
{
  title: "Climate Action Timeline",
  subtitle: "Key Milestones",
  layout: "timeline",
  icon: "Clock",
  content: {
    steps: [
      { title: "1997", text: "Kyoto Protocol adopted", icon: "Scroll" },
      { title: "2015", text: "Paris Agreement signed", icon: "FileText" },
      { title: "2021", text: "COP26 Glasgow summit", icon: "Users" }
    ]
  }
}
```

### 8. Bento Layout
Creates a grid of items with different sizes in a bento box style.

**Content Structure:**
- `items`: ContentItem[] - Array of up to 4 items

**Example:**
```typescript
{
  title: "Climate Solutions",
  subtitle: "Multi-faceted Approach",
  layout: "bento",
  icon: "Layers",
  content: {
    items: [
      { title: "Renewable Energy", text: "Transition to solar, wind, and hydroelectric power", icon: "Sun" },
      { title: "Electric Vehicles", text: "Reduce transportation emissions", icon: "Zap" },
      { title: "Reforestation", text: "Plant trees to absorb CO2", icon: "Leaf" },
      { title: "Carbon Capture", text: "Technology to remove CO2 from atmosphere", icon: "Cpu" }
    ]
  }
}
```

### 9. Features Layout
Lists features or capabilities in a dense grid.

**Content Structure:**
- `items`: ContentItem[] - Array of feature items

**Example:**
```typescript
{
  title: "Climate Action",
  subtitle: "Key Initiatives",
  layout: "features",
  icon: "CheckCircle",
  content: {
    items: [
      { title: "Carbon Tax", text: "Implement taxes on carbon emissions", icon: "DollarSign" },
      { title: "Energy Efficiency", text: "Reduce energy consumption in buildings", icon: "Home" },
      { title: "Sustainable Agriculture", text: "Adopt farming practices that reduce emissions", icon: "Seedling" },
      { title: "Circular Economy", text: "Reduce waste through recycling and reuse", icon: "Recycle" }
    ]
  }
}
```

### 10. Process Layout
Displays a process flow with connected steps.

**Content Structure:**
- `steps`: ContentItem[] - Array of process steps

**Example:**
```typescript
{
  title: "Climate Policy Process",
  subtitle: "From Agreement to Implementation",
  layout: "process",
  icon: "FlowChart",
  content: {
    steps: [
      { title: "Assessment", text: "Evaluate current climate status and risks", icon: "Search" },
      { title: "Policy Design", text: "Create effective climate policies", icon: "FileText" },
      { title: "Implementation", text: "Put policies into practice", icon: "Wrench" }
    ]
  }
}
```

### 11. Pyramid Layout
Shows hierarchical information in a pyramid structure.

**Content Structure:**
- `levels`: ContentItem[] - Array of hierarchical levels (top to bottom)

**Example:**
```typescript
{
  title: "Climate Action Hierarchy",
  subtitle: "Priority Levels",
  layout: "pyramid",
  icon: "Triangle",
  content: {
    levels: [
      { title: "Global Cooperation", text: "International agreements and coordination", icon: "Globe" },
      { title: "National Policies", text: "Government regulations and incentives", icon: "Landmark" },
      { title: "Individual Action", text: "Personal lifestyle changes and choices", icon: "User" }
    ]
  }
}
```

## Available Icons

The framework supports a wide range of Lucide React icons, including but not limited to:
- Brain, Gavel, Users, Zap, Globe, Shield, Scale
- Landmark, Building, Scroll, Coins, Eye, Network
- Lock, Fingerprint, Vote, Activity, Target, TrendingUp
- Book, Briefcase, Flag, Map, MessageCircle, CheckCircle
- User, Award, FileText, PieChart, Layers, ArrowRight
- Quote, Star, Box, Hexagon, Circle, Layout
- Thermometer, Sun, Droplet, TrendingDown, DollarSign
- Search, Cpu, Anchor, Satellite, Compass

## Color Themes

Colors can be defined using Tailwind CSS classes and their corresponding hex values:

```typescript
themeGradient: "bg-[radial-gradient(ellipse_at_top,_var(--tw-gradient-stops))] from-blue-900 via-[#1a1f3a] to-slate-950",
accentColor: "text-blue-400",
secondaryColor: "text-cyan-300",
accentColorHex: "#60a5fa",
secondaryColorHex: "#67e8f9",
```

## Example Presentation

Here's a small example of a complete presentation defined in constants.ts:

```typescript
export const CLIMATE_PRESENTATION: Presentation = {
  id: 1,
  title: "Climate Change Challenges",
  shortTitle: "Climate Challenges",
  themeGradient: "bg-[radial-gradient(ellipse_at_top,_var(--tw-gradient-stops))] from-green-900 via-[#1a2f1a] to-slate-950",
  accentColor: "text-green-400",
  secondaryColor: "text-emerald-300",
  accentColorHex: "#4ade80",
  secondaryColorHex: "#6ee7b7",
  backgroundType: "leaves",
  slides: [
    {
      title: "Climate Crisis",
      subtitle: "A Global Challenge",
      layout: "split",
      icon: "Globe",
      content: {
        left: "Climate change is one of the most pressing challenges facing humanity today.",
        right: [
          { title: "Rising Temperatures", text: "Global temperatures are increasing at an alarming rate", icon: "Thermometer" },
          { title: "Extreme Weather", text: "More frequent and intense weather events", icon: "Zap" },
          { title: "Ecosystem Impact", text: "Disruption of natural habitats and biodiversity", icon: "Leaf" }
        ]
      }
    },
    {
      title: "Urgent Action Needed",
      subtitle: "A Call to Action",
      layout: "center-quote",
      icon: "Quote",
      content: {
        quote: "We are the first generation to feel the effect of climate change and the last generation who can do something about it.",
        author: "Barack Obama",
        points: ["Urgency", "Responsibility", "Action"]
      }
    },
    {
      title: "Climate Statistics",
      subtitle: "The Numbers Speak",
      layout: "stats",
      icon: "Activity",
      content: {
        items: [
          { title: "CO2 Increase", text: "Atmospheric CO2 levels", value: "48%", icon: "TrendingUp" },
          { title: "Arctic Ice Loss", text: "Decline since 1979", value: "13.1%", icon: "Snowflake" },
          { title: "Species Risk", text: "Threatened with extinction", value: "1M", icon: "Heart" }
        ]
      }
    },
    {
      title: "Climate Solutions",
      subtitle: "Multi-faceted Approach",
      layout: "bento",
      icon: "Layers",
      content: {
        items: [
          { title: "Renewable Energy", text: "Transition to clean energy sources", icon: "Sun" },
          { title: "Carbon Capture", text: "Technology to remove CO2", icon: "Cpu" },
          { title: "Reforestation", text: "Plant trees to absorb CO2", icon: "Leaf" },
          { title: "Policy Changes", text: "Implement climate-friendly policies", icon: "Scroll" }
        ]
      }
    },
    {
      title: "Climate Action Timeline",
      subtitle: "Key Milestones",
      layout: "timeline",
      icon: "Clock",
      content: {
        steps: [
          { title: "1997", text: "Kyoto Protocol adopted", icon: "Scroll" },
          { title: "2015", text: "Paris Agreement signed", icon: "FileText" },
          { title: "2021", text: "COP26 Glasgow summit", icon: "Users" }
        ]
      }
    }
  ]
};
```

## Tips for Effective Presentations

1. **Keep it concise** - Use short, impactful text on slides
2. **Visual consistency** - Maintain a consistent color scheme throughout
3. **Logical flow** - Structure slides to tell a coherent story
4. **Balance text and visuals** - Use icons and layouts to break up text
5. **Choose appropriate layouts** - Match the layout to the content type
6. **Limit slide count** - Focus on key points rather than overwhelming with information

## Customization

You can customize:
- Color schemes by adjusting theme gradients and color values
- Background types (matrix, leaves, constellation)
- Icons for visual emphasis
- Animations and transitions (predefined but can be customized in components)