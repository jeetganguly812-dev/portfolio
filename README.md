# Jeet Ganguly — Developer Portfolio

A responsive, single-page developer portfolio website built for **Jeet Ganguly**, 1st-semester B.Tech Computer Science & Engineering (Artificial Intelligence & Machine Learning) undergraduate at **Newton School of Technology, Pune**.

---

## 🎨 Visual Aesthetics & Highlights

- **Palette**: Deep Obsidian/Slate background (`#0A0E17`), elevated glassmorphic cards (`#111827`), crisp borders (`#1F2937`).
- **Accents**: Electric Cyan (`#38BDF8`) & Emerald Green (`#10B981`) for live status indicators and interactive hover glows.
- **Typography**: Paired geometric sans-serif (**Inter**) with technical monospace (**JetBrains Mono**) for badges, repository tags, and metadata.
- **Zero Broken External Dependencies**: 100% inlined SVG icons (no external icon font scripts or images that fail offline).
- **Interactive Micro-interactions**:
  - Sticky blurred header with scroll-spy navigation.
  - One-click **Copy Email** to clipboard with toast confirmation.
  - Interactive contact form with simulated submission status toast.
  - Responsive mobile drawer navigation.

---

## 📂 Section Layout Structure

1. **Navigation Bar**: Sticky blur header with `jeet.dev` branding and smooth anchor links.
2. **Hero & About Me**: Headline, title, 2–3 sentence introduction, live status indicator, and dual CTA buttons.
3. **Skills**: Modern pill badges across **Programming & Core Dev**, **AI & Deep Learning**, and **Hardware & Prototyping**.
4. **S&AI Open-Source Contributions (Flagship Spotlight)**: High-priority cards with repository names, PR status badges (Merged / Under Review), and direct pull request link buttons.
5. **Projects**: 2-column grid showcasing the **Hacktoberfest Application** and **Arduino Hardware & Embedded Systems** projects.
6. **Education & Achievements**: Dual-card layout covering Newton School of Technology (B.Tech AI/ML) and key builder milestones.
7. **Contact**: Two-column layout with quick email copy, GitHub/LinkedIn links, and an interactive contact form with toast alerts.

---

## 🚀 Quick Start / Local Preview

You can open `index.html` directly in any web browser:

```bash
# On macOS
open index.html

# Or run a local Python HTTP server
python3 -m http.server 3000
```
Then navigate to `http://localhost:3000`.

---

## 🛠️ Easy Customization Guide

- **Update Email**: Search for `[your.email@example.com]` in `index.html` and replace it with your actual contact address.
- **Update Social Links**: Search for `https://github.com` and `https://linkedin.com` to insert your GitHub and LinkedIn profile URLs.
- **Update S&AI Links**: Search for `[s-and-ai/` in the Open Source section and paste your actual PR links.
