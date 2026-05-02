
# **ETHIO•KCAL — Ethiopian Food Nutrition Companion**  
A premium, cinematic, culturally authentic nutrition tracker built for Ethiopian cuisine.

ETHIO•KCAL helps users explore, track, and understand the nutritional profile of Ethiopian foods with precision. Designed with a **Dark Premium + Royal Ethiopian Gold** aesthetic, the app blends cultural pride with modern analytics, offering a polished, intuitive experience for everyday users and nutrition‑focused professionals.

---

## ✨ **Features**
### 🍽️ **Smart Ethiopian Food Database**
- Curated Ethiopian dishes with accurate macros  
- Ingredient‑level breakdowns  
- Dynamic portion scaling  

### 📊 **Advanced Analytics**
- Daily totals engine  
- Meal‑level summaries  
- Auto‑sorting with dynamic icons  
- Health Score algorithm  

### 🧩 **Modular, Premium UI**
- Cinematic dark interface with Ethiopian gold accents  
- Micro‑summary components  
- Unified grid layout  
- Drop‑in ready modules for future expansion  

### 🥗 **Plate Builder**
- Add foods with animated interactions  
- Real‑time macro calculations  
- Reset systems with granular control  

### 🔍 **Comparison Engine**
- Compare dishes side‑by‑side  
- Highlight macro differences  
- Visual indicators for healthier choices  

### 📤 **Share & Export (Optional Future Module)**
- Social‑ready nutrition cards  
- Exportable summaries  

---

## 🛠️ **Tech Stack**
| Layer | Technology |
|-------|------------|
| Frontend | HTML, CSS, JavaScript |
| UI/UX | Custom Dark Premium + Ethiopian Gold theme |
| Data | foods.json (structured Ethiopian food dataset) |
| Architecture | Modular, component‑driven layout |

---

## 📁 **Project Structure**
```
/assets
   /css
   /js
   /images

/data
   foods.json

/scripts
   comparison.js
   plateBuilder.js
   totalsEngine.js
   resetControls.js

index.html
README.md
```

---

## 📄 **foods.json Schema**
```json
{
  "id": "unique-food-id",
  "name": "Food Name",
  "category": "Entrée | Side | Breakfast | Beverage | etc.",
  "macros": {
    "calories": 0,
    "protein": 0,
    "carbs": 0,
    "fat": 0
  },
  "serving": {
    "unit": "g | ml | piece",
    "amount": 0
  }
}
```

---

## 🚀 **Getting Started**
### 1. Clone the repo
```bash
git clone https://github.com/your-username/ethiokcal.git
```

### 2. Open the project
Just open `index.html` in your browser — no build tools required.

### 3. Customize (Optional)
- Add new foods to `foods.json`  
- Modify UI colors in `/assets/css/theme.css`  
- Extend modules in `/scripts`  

---

## 🤝 **Contributing**
ETHIO•KCAL welcomes contributions that maintain:
- Premium, cinematic design language  
- Cultural authenticity  
- Modular, drop‑in ready code  
- Clear, professional documentation  

Before contributing:
1. Open an issue describing your proposal  
2. Follow the existing code style  
3. Submit a PR with a clear description  

---

## 🏛️ **Credits**
- **Design & Creative Direction:** Mohammed  
- **Technical Architecture:** Mohammed  
- **Cultural & Culinary Research:** ETHIO•KCAL Team  
- **UI/UX Philosophy:** Premium Dark + Royal Ethiopian Gold  

---

## 🔮 **Roadmap**
- Mobile‑optimized layout  
- User accounts & cloud sync  
- AI‑powered food recognition  
- Weekly health insights  
- Exportable nutrition reports  
