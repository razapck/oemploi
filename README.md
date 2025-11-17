# oemploi 🧩

Microservice Node.js pour la gestion de la table `offres` dans Supabase.

## 🚀 Fonctionnalités
- CRUD complet sur la table `offres`
- Recherche et pagination
- API REST via Express
- Validation des données avec `zod`
- Facile à déployer via Docker ou Render/Fly.io

## 📦 Installation

```bash
git clone https://github.com/your-username/oemploi.git
cd oemploi
npm install
```

## ⚙️ Configuration

Crée un fichier `.env` à partir de `.env.example` :

```bash
cp .env.example .env
```

Puis remplis-le avec tes infos Supabase.

## 🧪 Développement

Lance le service en mode dev :

```bash
npm run dev
```

## 🐳 Docker

```bash
docker build -t oemploi .
docker run -p 3000:3000 --env-file .env oemploi
```

## 📡 Endpoints

- `GET /api/offres` — liste paginée
- `GET /api/offres/:idOrRef` — récupère une offre via ID ou ref
- `POST /api/offres` — crée une offre
- `PUT /api/offres/:id` — met à jour une offre
- `POST /api/offres/:id/publish` — publie / change statut
- `DELETE /api/offres/:id` — supprime une offre

---

## 🛠️ TODO

- Swagger documentation
- Auth API Key
- Admin UI
# oemploi
