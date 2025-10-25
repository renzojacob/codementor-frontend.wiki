# codementor-frontend Folder Structure


codementor-frontend/
├─ public/                     _Static assets served directly_ 
│   ├─ favicon.ico
│   └─ robots.txt
│
├─ src/
│   ├─ assets/                 _Images, fonts, icons, etc._ 
│   │   ├─ images/
│   │   └─ fonts/
│   │
│   ├─ components/             _Reusable Vue components_ 
│   │   ├─ ui/                 _Small, generic UI components (buttons, inputs)_ 
│   │   └─ layout/             _Layout components (Header, Footer, Sidebar)_ 
│   │
│   ├─ composables/            _Vue 3 Composition API utilities_ 
│   │   └─ useFetch.js
│   │
│   ├─ pages/                  _Page-level components (for SPA routing or MPA entry)_ 
│   │   ├─ Home.vue
│   │   ├─ About.vue
│   │   └─ admin/
│   │       └─ Dashboard.vue
│   │
│   ├─ layouts/                _App layouts_ 
│   │   └─ MainLayout.vue
│   │
│   ├─ router/                 _Vue Router configuration (SPA routes)_ 
│   │   └─ index.js
│   │
│   ├─ store/                  _Pinia / Vuex stores_ 
│   │   └─ index.js
│   │
│   ├─ styles/                 _Tailwind + global CSS_ 
│   │   ├─ main.css            _Tailwind entry_ 
│   │   └─ variables.css
│   │
│   ├─ utils/                  _Helper functions_ 
│   │   └─ formatDate.js
│   │
│   ├─ views/                  _Optional: SPA “pages” directory_ 
│   │   └─ NotFound.vue
│   │
│   ├─ App.vue
│   └─ main.js                 _Entry point_ 
│
├─ tailwind.config.js           _Tailwind configuration_ 
├─ postcss.config.js            _PostCSS config for Tailwind_ 
├─ vite.config.js               _Vite configuration_ 
├─ package.json
└─ package-lock.json
