<h1 align="center">Lora Charts</h1>
<h3 align="center">Angular chart components drawn with D3</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white" alt="Angular" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/D3.js-F9A03C?style=for-the-badge&logo=d3dotjs&logoColor=white" alt="D3.js" />
  <img src="https://img.shields.io/badge/Storybook-FF4785?style=for-the-badge&logo=storybook&logoColor=white" alt="Storybook" />
  <img src="https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white" alt="Vitest" />
  <img src="https://img.shields.io/badge/License-MIT-1E40AF?style=for-the-badge" alt="License MIT" />
</p>

A modern, interactive charting library built with Angular and D3.js, featuring beautiful glass-morphism designs and smooth animations.

**Status:** early (`0.0.x` on [npm](https://www.npmjs.com/package/lora-charts)). Charts have a fixed `width` and `height` and do not resize with their container.

## How it works

![Data and config go into a chart component that draws SVG with D3, themed by ThemeService](.github/assets/chart-flow.svg)

## ✨ Features

- **10 chart types**: Area, Bar, Gauge, Heatmap, Line, Pie, Scatter, Treemap, Wordcloud and WorldMap (WorldMap downloads map data from a CDN)
- **Modern Design**: Glass-morphism effects with smooth animations
- **Interactive**: Tooltips and hover effects; zoom in the scatter chart
- **TypeScript**: Fully typed for better developer experience
- **Theme Support**: Customizable themes with CSS variables
- **Storybook**: Interactive documentation and component playground

## 📦 Installation

```bash
npm install lora-charts
```

## 🚀 Quick Start

### Basic Usage

```typescript
import { Bar } from 'lora-charts';

@Component({
  selector: 'app-example',
  standalone: true,
  imports: [Bar],
  template: `
    <app-bar
      [data]="chartData"
      [width]="800"
      [height]="500"
      [config]="{ animated: true, showGrid: true }"
    />
  `
})
export class ExampleComponent {
  chartData = [
    { label: 'Q1', value: 4500 },
    { label: 'Q2', value: 5200 },
    { label: 'Q3', value: 6100 },
    { label: 'Q4', value: 7300 },
  ];
}
```

## 📊 Available Charts

### Bar Chart
Perfect for comparing values across categories.
```typescript
import { Bar } from 'lora-charts';
```

### Line Chart
Ideal for showing trends over time.
```typescript
import { Line } from 'lora-charts';
```

### Area Chart
Similar to line charts with filled areas.
```typescript
import { Area } from 'lora-charts';
```

### Pie Chart
Great for showing proportions and percentages.
```typescript
import { Pie } from 'lora-charts';
```

### Scatter Chart
Perfect for showing correlations and data distributions.
```typescript
import { Scatter } from 'lora-charts';
```

### Heatmap
Ideal for visualizing data density and patterns.
```typescript
import { Heatmap } from 'lora-charts';
```

### Treemap
Great for hierarchical data visualization.
```typescript
import { Treemap } from 'lora-charts';
```

### Gauge Chart
Perfect for showing progress and KPIs.
```typescript
import { Gauge } from 'lora-charts';
```

### Wordcloud
Visualize word frequencies and text data.
```typescript
import { Wordcloud } from 'lora-charts';
```

## 🎨 Theming

Lora Charts supports custom themes through CSS variables and JSON configuration.

### Using Theme Service

```typescript
import { ThemeService } from 'lora-charts';

constructor(private themeService: ThemeService) {
  this.themeService.loadAndSetTheme('/themes/main.json');
}
```

### Theme Configuration

A theme file needs every section, including `borders` and `animations`. Start from a copy of [public/themes/main.json](public/themes/main.json).

## ⚙️ Configuration

Each chart accepts a `config` object for customization:

### Bar Chart Config
```typescript
{
  orientation?: 'vertical' | 'horizontal';
  showGrid?: boolean;
  showValues?: boolean;
  animated?: boolean;
  barRadius?: number;
  barPadding?: number;
  colors?: string[];
  customTooltip?: (data) => TooltipConfig;
}
```

### Scatter Chart Config
```typescript
{
  showGrid?: boolean;
  animated?: boolean;
  colors?: string[];
  minBubbleSize?: number;
  maxBubbleSize?: number;
  enableZoom?: boolean;
  xAxisLabel?: string;
  yAxisLabel?: string;
  customTooltip?: (data) => TooltipConfig;
}
```

## 🔧 Development

### Prerequisites
- Node.js 22+
- npm 11.7.0

### Setup

```bash
# Clone the repository
git clone https://github.com/HenriqueCosta05/Lora-Charts
cd Lora-Charts

# Install dependencies
npm install

# Run Storybook
npm run storybook

# Build the library / run tests
npm run build:lib
npm test
```

### Project Structure

```
lora-charts/
├── src/
│   ├── components/
│   │   ├── base/              # Base chart components
│   │   │   ├── axis/
│   │   │   ├── chart-container/
│   │   │   ├── grid/
│   │   │   ├── legend/
│   │   │   └── tooltip/
│   │   └── charts/            # Chart implementations
│   │       ├── area/
│   │       ├── bar/
│   │       ├── gauge/
│   │       ├── heatmap/
│   │       ├── line/
│   │       ├── pie/
│   │       ├── scatter/
│   │       ├── treemap/
│   │       └── wordcloud/
│   ├── services/              # Theme and utility services
│   ├── stories/               # Storybook stories
│   ├── types/                 # TypeScript types
│   └── utils/                 # Helper functions
├── public/
│   └── themes/                # Theme configurations
└── .storybook/                # Storybook configuration
```

## 📚 Documentation

Full documentation is available in Storybook:

```bash
npm run storybook
```

Then navigate to `http://localhost:6006`

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

MIT, as declared in the library `package.json`.

## 🔗 Links

- [GitHub Repository](https://github.com/HenriqueCosta05/Lora-Charts)
- [npm package](https://www.npmjs.com/package/lora-charts)
- [Storybook Documentation](http://localhost:6006)
- [D3.js Documentation](https://d3js.org/)
- [Angular Documentation](https://angular.io/)

## 👨‍💻 Author

**Henrique Costa**
- GitHub: [@HenriqueCosta05](https://github.com/HenriqueCosta05)

---

Made with ❤️ using Angular and D3.js
