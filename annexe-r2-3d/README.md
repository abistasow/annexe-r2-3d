# Annexe d'habitation R+2 — Modèle 3D interactif

**ملحق سكني R+2 — نموذج ثلاثي الأبعاد تفاعلي**

![Vue extérieure — toiture en tuile](docs/preview-roof.png)

Un modèle 3D interactif qui s'ouvre dans le navigateur, réalisé à partir de deux plans :
- `plans/ANNEXE_D_HABITATION_R+2.pdf` : le plan de l'étage (R+2)
- `plans/TOITURE_EN_TUILE.pdf` : le plan de la toiture en tuile

Aucune installation n'est nécessaire : tout fonctionne directement dans le navigateur, sur ordinateur comme sur téléphone.

---

## Ce que montre le modèle / ما يعرضه النموذج

| Français | العربية |
|---|---|
| Chambre 4.00 × 6.25 m | غرفة نوم 4.00 × 6.25 م |
| Séjour + salle à manger + cuisine américaine 8.23 × 8.45 m | صالة + سفرة + مطبخ مفتوح 8.23 × 8.45 م |
| Toilette 2.50 × 1.85 m + dressing | حمام 2.50 × 1.85 م + غرفة ملابس |
| Grande terrasse en L avec escalier | تراس كبير على شكل L مع الدرج |
| Toiture en tuile : pignon au nord, croupe au sud, aile est avec noues | سقف قرميد: جملون شمالي، جزء هرمي جنوبي، وجناح شرقي يلتقي بالسقف الرئيسي في زاويتين داخليتين |
| Vides sur cour (avant, arrière, patio) | الأفنية (أمامي، خلفي، باتيو) |

![Vue de dessus — R+2](docs/preview-top.png)

## Utilisation / طريقة الاستخدام

- **Faire pivoter** : glisser avec la souris ou un doigt · **التدوير**: اسحب بالماوس أو بالإصبع
- **Zoomer** : molette ou pincer · **التكبير**: عجلة الماوس أو بإصبعين
- **Toiture en tuile / R+2 (intérieur)** : afficher le toit ou l'enlever pour voir l'intérieur · **السقف / الطابق**: لإظهار السقف أو إزالته
- **Vue** : perspective, dessus, rapprochée · **منظور / علوي / قريب**
- **Étages inférieurs, noms** : afficher ou masquer · **الطوابق السفلية والأسماء**: للإظهار والإخفاء
- **Soleil** : changer l'heure pour voir les ombres · **الشمس**: لتغيير وقت اليوم ورؤية الظلال

![Vue intérieure](docs/preview-interior.png)

## Hypothèses du modèle / افتراضات النموذج

- Les dimensions du plan sont respectées (échelle relevée sur les cotes 8.23, 8.45, 6.25 et 4.00).
- La hauteur d'étage est fixée à **3.30 m**, et la hauteur sous plafond à **3.00 m**, faute de coupe.
- La pente de la toiture principale est d'environ **30°**.
- Les portes et fenêtres sont placées de façon **approximative**, d'après les symboles du plan.
- Le RDC et le R+1 sont représentés en **volume simplifié**, faute de leurs plans.

> Pour un modèle plus précis, il suffit d'ajouter les coupes, les façades et les plans du RDC et du R+1.

## Mettre en ligne avec GitHub Pages

1. Créer un dépôt sur GitHub, par exemple `annexe-r2-3d`.
2. Y téléverser **tout le contenu de ce dossier**, en gardant `index.html` à la racine (*Add file → Upload files*).
3. Aller dans *Settings → Pages → Build and deployment*, choisir **Deploy from a branch**, puis la branche `main` et le dossier `/ (root)`, et enregistrer.
4. Après une ou deux minutes, le modèle est en ligne à l'adresse :
   `https://<nom-utilisateur>.github.io/annexe-r2-3d/`

Pour l'ouvrir en local, il suffit d'ouvrir `index.html` en double-cliquant dessus.

## Structure

```
index.html          ← le modèle 3D (page principale)
THREE-LICENSE.txt   ← licence de three.js r147 (MIT), intégrée dans index.html
plans/              ← plans PDF d'origine
docs/               ← captures d'écran pour ce README
.nojekyll           ← pour que GitHub Pages serve les fichiers tels quels
```

## Crédits

Modèle réalisé par **Abdou Sow**, à partir des plans fournis.
Rendu 3D : [three.js](https://threejs.org) (MIT).
