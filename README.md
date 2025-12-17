# Vihan's Tech Software Solutions - Portfolio Website

A modern, SEO-optimized Next.js portfolio website for Vihan's Tech Software Solutions, built with TypeScript, Tailwind CSS, and Framer Motion.

## 🚀 Features

- **Modern UI/UX**: Clean, minimal design with smooth animations
- **SEO Optimized**: Comprehensive metadata, OpenGraph tags, and Schema.org structured data
- **Fully Responsive**: Mobile-first design that works on all devices
- **Performance**: Optimized images, fast loading times, and efficient code
- **Accessibility**: ARIA labels and semantic HTML throughout
- **TypeScript**: Full type safety for better development experience

## 📁 Project Structure

```
├── app/
│   ├── about/          # About page
│   ├── ceo/            # CEO profile page
│   ├── contact/        # Contact page with form
│   ├── portfolio/      # Portfolio/projects page
│   ├── services/       # Services page
│   ├── testimonials/   # Testimonials page
│   ├── globals.css     # Global styles
│   ├── layout.tsx      # Root layout
│   └── page.tsx        # Home page
├── components/
│   ├── Breadcrumbs.tsx
│   ├── Button.tsx
│   ├── Footer.tsx
│   ├── Navbar.tsx
│   ├── ProjectCard.tsx
│   ├── ServiceCard.tsx
│   └── TestimonialCard.tsx
└── ...
```

## 🛠️ Tech Stack

- **Next.js 14** (App Router)
- **TypeScript**
- **Tailwind CSS**
- **Framer Motion** (animations)
- **Lucide React** (icons)

## 📦 Installation

1. Install dependencies:
```bash
npm install
```

2. Run the development server:
```bash
npm run dev
```

3. Open [http://localhost:3000](http://localhost:3000) in your browser.

## 🏗️ Build for Production

```bash
npm run build
npm start
```

## 📄 Pages

- **Home** (`/`) - Hero section, services overview, portfolio highlights, CEO highlight, testimonials
- **About** (`/about`) - Company introduction, mission, vision, values
- **CEO** (`/ceo`) - CEO profile and leadership philosophy
- **Services** (`/services`) - Tech and non-tech services
- **Portfolio** (`/portfolio`) - Project showcase
- **Testimonials** (`/testimonials`) - Client testimonials
- **Contact** (`/contact`) - Contact form and information

## 🎨 Customization

### Colors

Edit `tailwind.config.ts` to customize the color scheme. The primary color is set to blue.

### Content

Update content in each page file located in the `app/` directory.

### Images

Replace placeholder images with your actual images. Update image paths in:
- `app/portfolio/page.tsx`
- `app/ceo/page.tsx` (CEO photo placeholder)

## 🔍 SEO Features

- Metadata API for all pages
- OpenGraph tags
- Twitter Card metadata
- Schema.org structured data (Organization, Person, ContactPage, BreadcrumbList)
- Semantic HTML
- Optimized heading hierarchy

## 📝 Form Handling

The contact form currently uses a simulated submission. To connect it to a real backend:

1. Create an API route in `app/api/contact/route.ts`
2. Update the form submission handler in `app/contact/page.tsx`

## 🚀 Deployment

This project is ready to deploy on:
- **Vercel** (recommended for Next.js)
- **Netlify**
- **Any Node.js hosting platform**

## 📧 Contact Information

Update contact information in:
- `app/contact/page.tsx`
- `components/Footer.tsx`
- `app/layout.tsx` (metadata)

## 📄 License

This project is proprietary software for Vihan's Tech Software Solutions.

---

Built with ❤️ for Vihan's Tech Software Solutions

