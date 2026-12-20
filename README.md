# PawConnect – Pet Adoption Platform
npm install && npm run dev
Demo logins (password demo123): adopter@pawconnect.com / shelter@pawconnect.com

## Getting Started

1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the development server:
   ```bash
   npm run dev
   ```
3. Build for production:
   ```bash
   npm run build
   ```
4. Preview the production build:
   ```bash
   npm run preview
   ```

## Features

- Browse, search, and filter adoptable pets by category and attributes
- Detailed pet profile pages with adoption eligibility information
- Guided adoption application form with client-side validation
- Role-based dashboards for adopters and animal shelters
- Persistent client-side state using localStorage
- Responsive UI built with React, Vite, Tailwind CSS, and Lucide icons

## Project Structure

```text
src/
├── components/   # Reusable UI, pet, and dashboard components
├── context/      # Global AppContext state provider
├── data/         # Seed dataset for adoptable pets
├── hooks/        # Custom hooks (useLocalStorage)
├── layouts/      # Shared MainLayout wrapper
├── pages/        # Route-level pages (Home, FindPet, Apply, Dashboards, Auth)
├── utils/        # Validation helpers
├── App.jsx       # Route configuration
├── index.css     # Global Tailwind styles
└── main.jsx      # Application entry point
```
