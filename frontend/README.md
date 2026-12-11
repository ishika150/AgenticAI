# Frontend

React and Vite frontend for the AI Research Assistant.

## Development

From this directory:

```bash
npm install
npm run dev
```

The development server runs at `http://localhost:5173` and connects to the backend at
`http://localhost:8000` by default. To use another backend URL, create `.env.local`:

```env
VITE_API_URL=https://your-backend.example.com
```

## Production build

```bash
npm run build
npm run preview
```
