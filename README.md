# 1. Décompresser l'archive
tar -xzf sports-aggregator.tar.gz
cd sports-aggregator

# 2. Installation automatique
chmod +x setup.sh
./setup.sh

# 3. Configurer les clés API dans backend/.env
# Obtenir gratuitement sur :
# - https://odds-api.io
# - https://sportsdata.io
# - https://betstack.com/api

# 4. Lancer le backend
cd backend && npm run dev

# 5. Lancer le frontend (nouveau terminal)
cd frontend && npm run dev

# 6. Ouvrir http://localhost:3000
```

### 🎨 Points forts du design

- **Palette unique** : Noir profond avec accents orange (#ff6b35) et doré (#f7931e)
- **Typographie distinctive** : Abril Fatface (titres) + Work Sans (corps)
- **Effets visuels** : Grain texture, ombres élégantes, animations fluides
- **États interactifs** : Hover effects, animations de chargement, transitions
- **Responsive** : Optimisé mobile/tablette/desktop

### 🔄 Architecture du système
```
APIs externes → Agrégation → Normalisation → Fusion → SQLite → API REST → React Frontend
