📊 Enterprise Dashboard

Enterprise-level Angular dashboard with real-time data, performance optimizations, and scalable architecture.

🚀 Features

Dynamic Data Table → Sorting, filtering, pagination, and virtual scroll for large datasets.

Real-time Updates → RxJS + WebSocket/Firebase integration for live data streams.

Performance Optimizations →

ChangeDetectionStrategy.OnPush

trackBy functions

Lazy-loaded modules

Bundle size reduction

Responsive Layout → Optimized for desktop, tablet, and mobile.

Scalable Architecture → Feature-based folder structure, reusable services & components.

🛠️ Tech Stack

Frontend: Angular 17+, TypeScript, RxJS

UI: Angular Material, SCSS, Flex Layout

Charts: Recharts / ngx-charts (or similar)

Testing: Jest / Karma + Jasmine

Build Tools: Nx Workspace, PNPM

CI/CD: GitHub Actions

📂 Project Structure
/src
 ├── app
 │    ├── core        # Core services (API, WebSocket, interceptors)
 │    ├── features    # Feature modules (dashboard, auth, etc.)
 │    ├── shared      # Reusable components & utilities
 │    └── app.module.ts
 └── assets

⚡ Getting Started
Prerequisites

Node.js 20+

Angular CLI 17+

PNPM or NPM

Installation
# Clone repo
git clone https://github.com/pelinoksuz/angular-performance-dashboard#
cd enterprise-dashboard

# Install dependencies
pnpm install

# Run app
pnpm start
