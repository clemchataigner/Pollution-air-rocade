# Pollution de l'air aux abords de la rocade

> PTUT – SAÉ 3.03 – BUT2 Mesures Physiques, IUT de Bordeaux – janvier 2026

**Comment la concentration en polluants atmosphériques évolue-t-elle selon un gradient de distance par rapport à l'axe de la rocade ?**

Campagne de mesure du CO₂, du NO₂, de l'O₃ et des particules fines (PM10, PM2,5) en quatre points autour du campus, avec un capteur portable **Aeroqual Series 500**, suivie d'une évaluation des incertitudes.

> [!NOTE]
> Ce projet est publié tel qu'il a été soumis à l'évaluation (note obtenue : **10/20**). Il peut donc comporter des erreurs ou des approximations, qui n'ont pas été corrigées depuis.

📊 **[Support de soutenance (PDF)](support-presentation.pdf)** · 📈 **[Cahier de laboratoire (XLSX)](mesures.xlsx)**

## Sommaire

1. [Protocole](#protocole)
2. [Composés mesurés](#composés-mesurés)
3. [Évaluation des incertitudes](#évaluation-des-incertitudes)
4. [Résultats](#résultats)
5. [Analyse et limites](#analyse-et-limites)
6. [Compétences mobilisées](#compétences-mobilisées)
7. [Équipe](#équipe)
8. [Organisation du dépôt](#organisation-du-dépôt)

## Protocole

| Point de mesure | Distance à la rocade (environ) | Objectif |
|---|---|---|
| Pont au-dessus de la rocade | 0 m | Mesurer au plus près de la source |
| IUT, bâtiment MP, rez-de-chaussée | 60 m | Lieu fréquenté au quotidien |
| IUT, bâtiment MP, 3ᵉ étage (extérieur) | 60 m | Étudier l'influence de la hauteur |
| Université Bordeaux Montaigne | 750 m | Point de référence éloigné |

La campagne exploitée date du **2 décembre 2025**, par temps de pluie. Trois relevés sont effectués par point et par grandeur, avec la température et l'humidité, en suivant le protocole de la documentation du capteur.

## Composés mesurés

| Composé | Lien avec le trafic routier |
|---|---|
| CO₂ | Combustion des carburants fossiles |
| NO₂ | Oxydes d'azote émis par les véhicules diesel et essence |
| O₃ | Formé sous l'effet du soleil à partir de précurseurs (NOx, COV) |
| PM10 et PM2,5 | Usure des pneus et des freins, combustion, remise en suspension des poussières |

## Évaluation des incertitudes

Pour chaque composé et chaque point, trois contributions sont prises en compte.

**Résolution** (loi rectangulaire, *d* : résolution du capteur) :

```math
u_{\mathrm{res}} = \frac{d/2}{\sqrt{3}}
```

**Répétabilité** (*s* : écart-type des mesures, *n* = 3) :

```math
u_{\mathrm{rep}} = \frac{s}{\sqrt{n}}
```

**Justesse**, calculée comme suit dans le cahier de laboratoire (x̄ : valeur moyenne) :

```math
\begin{aligned}
\mathrm{CO_2} &: \quad u_{\mathrm{just}} = 0 \\
\mathrm{NO_2} &: \quad u_{\mathrm{just}} = \frac{0{,}04}{\sqrt{3}}\ \mathrm{ppm} \\
\mathrm{O_3} &: \quad u_{\mathrm{just}} = 0{,}10 \times \bar{x} \\
\mathrm{PM} &: \quad u_{\mathrm{just}} = \frac{0{,}005/2 + 0{,}15 \times \bar{x}}{2}\ \mathrm{mg/m^3}
\end{aligned}
```

PM désigne ici les PM10 et les PM2,5.

**Incertitude composée et incertitude élargie** (*k* = 2) :

```math
u_c = \sqrt{u_{\mathrm{res}}^2 + u_{\mathrm{rep}}^2 + u_{\mathrm{just}}^2}
\qquad
U = 2\,u_c
```

## Résultats

Valeur moyenne ± incertitude élargie *U* (*k* = 2).

| Point | CO₂ (ppm) | NO₂ (ppm) | O₃ (ppm) | PM10 (mg/m³) | PM2,5 (mg/m³) |
|---|---|---|---|---|---|
| Pont rocade | 511 ± 13 | 0,036 ± 0,046 | 0,018 ± 0,005 | 0,017 ± 0,011 | 0,004 ± 0,003 |
| IUT, rez-de-chaussée | 493 ± 4 | 0,040 ± 0,046 | 0,051 ± 0,004 | 0,011 ± 0,005 | 0,003 ± 0,003 |
| IUT, 3ᵉ étage | 990 ± 27 | 0,017 ± 0,046 | 0,008 ± 0,004 | 0,011 ± 0,005 | 0,002 ± 0,003 |
| Montaigne | 521 ± 2 | 0,039 ± 0,046 | 0,000 ± 0,001 | 0,001 ± 0,005 | 0,001 ± 0,003 |

## Analyse et limites

- **Pas de gradient net** : sur cette campagne, les concentrations ne décroissent pas régulièrement avec la distance. Seules les PM10 et PM2,5 sont les plus élevées sur le pont et les plus faibles à Montaigne, avec des écarts à relativiser au vu des incertitudes.
- **Météo** : la pluie et l'humidité élevée ont pu réduire les concentrations mesurées. Une seule campagne ne permet pas de le vérifier.
- **CO₂ au 3ᵉ étage** : la valeur (990 ppm) est environ deux fois plus élevée qu'aux autres points. La configuration du bâtiment ou sa ventilation sont des pistes, non vérifiées.
- **Mesures proches des limites du capteur** : pour le NO₂ et plusieurs mesures de particules, l'incertitude est égale ou supérieure à la valeur mesurée. Ces résultats ne permettent pas de comparer les points entre eux.
- **Contraintes** : peu d'emplacements disponibles, peu de temps, et relevés notés à la main (capteur éteint entre chaque mesure).

## Compétences mobilisées

- Élaboration d'un protocole de mesure environnementale
- Utilisation d'un capteur de qualité de l'air et lecture de sa documentation technique
- Tenue d'un cahier de laboratoire
- Évaluation des incertitudes et analyse critique des résultats
- Travail en équipe et soutenance orale

## Équipe

Clément Chataigner · [LinkedIn](https://www.linkedin.com/in/clement-chataigner/)  
Cyprien Deveze · [LinkedIn](https://www.linkedin.com/in/cyprien-deveze/)  
Igor Hémous · [LinkedIn](https://www.linkedin.com/in/igor-h%C3%A9mous/)  
Thomas Marie-Sainte · [LinkedIn](https://www.linkedin.com/in/thomas-marie-sainte-/)  

## Organisation du dépôt

```
.
├── README.md
├── mesures.xlsx
└── support-presentation.pdf
```
