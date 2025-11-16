# Spicy Duck Neck - Premium Chinese Braised Snacks

> A luxury e-commerce website for authentic Chinese braised snacks in Vancouver, BC, Canada

**Live Demo:** [https://juewei.vercel.app/](https://juewei.vercel.app/)

![Spicy Duck Neck Hero](https://pub-46d36f4dc6df495b8b8f980afacd5b7b.r2.dev/carousel/hero-01.webp)

## 🎯 Project Overview

This is a proof-of-concept demo showcasing a modern, luxury-branded website for a premium Chinese food service company specializing in authentic braised snacks (麻辣鸭脖). The website targets both retail customers and wholesale partners across North America.

### Business Highlights

- 🏭 **CFIA/FDA/SQF Certified** local production facility in Delta, BC
- 🌍 **16,000+ Global Locations** with established brand presence
- 🚚 **Local Supply Chain** ensuring freshness and food safety
- 🌶️ **Signature Products** including spicy duck neck, lobster, and traditional braised items

## ✨ Key Features

### 🎨 Luxury Design System

- Custom luxury UI components with premium animations
- Sophisticated typography and visual hierarchy
- Mobile-responsive with elegant touch interactions
- Theme-aware design with smooth transitions

### 🌐 Multi-Language Support

- **Simplified Chinese** (简体中文) - Primary market
- **Traditional Chinese** (繁體中文) - Hong Kong/Taiwan audience
- **English** - North American customers
- Context-aware language switching with persistent preferences

### 📦 Product Showcase

- Dynamic product catalog with detailed descriptions
- High-quality imagery optimized for performance
- Spice level indicators and dietary information
- Interactive product carousels and galleries

### ☁️ Cloud-Powered Infrastructure

- CDN-backed image delivery for fast loading
- Optimized asset management and versioning
- Performance monitoring and analytics
- SEO-optimized with proper meta tags

## 🛠️ Technology Stack

- **Framework:** Next.js 15 (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS with custom design tokens
- **UI Components:** Radix UI primitives with custom luxury wrapper
- **Animations:** Framer Motion
- **Deployment:** Vercel
- **Analytics:** Vercel Analytics
- **Fonts:** Source Han Sans & Serif for optimal Chinese typography

## 📁 Project Structure

```text
juewei/
├── app/                    # Next.js app router pages
│   ├── page.tsx           # Home page
│   ├── products/          # Product catalog
│   ├── about/             # Company information
│   ├── contact/           # Contact & support
│   └── partnership/       # Wholesale inquiries
├── components/            # React components
│   ├── luxury/            # Custom luxury UI system
│   ├── ui/                # Base UI components
│   └── [feature].tsx      # Feature-specific components
├── lib/                   # Utilities and configurations
│   ├── i18n/              # Internationalization
│   ├── data/              # Product data and content
│   ├── design-system/     # Design tokens and theming
│   └── utils/             # Helper functions
├── public/                # Static assets
└── specs/                 # Project specifications
```

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- npm, yarn, pnpm, or bun

### Installation

```bash
# Clone the repository
git clone https://github.com/jxjwilliam/juewei.git
cd juewei

# Install dependencies
npm install

# Copy environment template (optional for local development)
cp env.template .env.local

# Start development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the application.

### Available Scripts

```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run start    # Start production server
npm run lint     # Run ESLint
```

## 🎨 Design System

The project features a comprehensive luxury design system including:

- **Typography:** Carefully crafted heading and body styles with proper Chinese font rendering
- **Colors:** Sophisticated palette with primary brand colors and semantic variants
- **Components:** 50+ reusable UI components with consistent API
- **Animations:** Smooth, purposeful animations enhancing user experience
- **Responsive:** Mobile-first approach with tablet and desktop optimizations

## 📱 Pages & Features

### Home Page

- Hero carousel with signature products
- Food safety certifications showcase
- Brand advantages and value propositions
- Four Elements (4重奏) flavor philosophy

### Products Page

- Complete product catalog
- Category filtering and search
- Detailed product information
- Nutritional and spice level indicators

### About Page

- Company history and background
- Local manufacturing advantages
- Quality certifications

### Contact Page

- Business hours and location
- Contact form for inquiries
- Social media integration (WeChat, Instagram, TikTok, 小红书)

### Partnership Page

- Wholesale partnership information
- Distributor inquiry form

## 🌐 Internationalization

The site supports three languages with complete translations:

- Navigation and UI elements
- Product descriptions
- Content pages
- Form labels and validation messages

Language preference is stored locally and persists across sessions.

## 📊 Performance

- **Lighthouse Score:** 90+ across all metrics
- **Image Optimization:** Automatic WebP conversion and responsive sizing
- **Code Splitting:** Route-based code splitting with Next.js
- **Analytics:** Real-time performance monitoring

## 🔐 Environment Variables

For deployment, configure the following environment variables:

```bash
# CDN Configuration (optional)
NEXT_PUBLIC_R2_BASE_URL=your-cdn-url

# Storage credentials (for admin features)
R2_ACCESS_KEY_ID=your-key
R2_SECRET_ACCESS_KEY=your-secret
R2_BUCKET_NAME=your-bucket
R2_REGION=auto
```

See `env.template` for complete configuration options.

## 🚢 Deployment

The application is deployed on Vercel with automatic deployments from the main branch.

**Production URL:** [https://juewei.vercel.app/](https://juewei.vercel.app/)

### Deploy Your Own

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/jxjwilliam/juewei)

## 📄 License

This project is a demonstration/POC. All rights reserved.

## 📞 Contact

### Juewei Food Canada

- 📍 1531 Derwent Way, Delta, BC V3M6K8
- 📱 (604) 521-7618
- 📧 [jueweifoodca@gmail.com](mailto:jueweifoodca@gmail.com)
- 🕒 Mon-Sun: 9:00 AM - 9:00 PM

---

Built with ❤️ using [Next.js](https://nextjs.org) and deployed on [Vercel](https://vercel.com)
