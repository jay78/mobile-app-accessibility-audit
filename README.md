# mobile-app-accessibility-audit

Skill Claude pour **concevoir, auditer et corriger l'accessibilité d'applications mobiles** iOS et Android, en s'appuyant sur les guidelines Apple (HIG Accessibility), Material Design (Android Accessibility) et les critères WCAG 2.2 / RGAA applicables au mobile.

## À quoi ça sert

- Conception d'un nouvel écran ou composant mobile
- Revue de code iOS (Swift/SwiftUI/UIKit) ou Android (Kotlin/Compose/XML)
- Audit d'accessibilité d'un parcours utilisateur mobile
- Correction d'écarts détectés par QA, store review (Apple/Google) ou audit externe
- Préparation d'une déclaration d'accessibilité (RGAA mobile) et plan d'actions
- Validation avant soumission App Store / Google Play

## Frameworks couverts

Natif : **SwiftUI**, **UIKit**, **Jetpack Compose**, **Android Views**
Cross-platform : **React Native**, **Flutter**

## Sources normatives

- Apple HIG – Accessibility
- Material Design – Accessibility
- WCAG 2.2 (niveau AA)
- RGAA – volet mobile
- EN 301 549 (chapitre 11)

## Installation

Place le fichier `mobile-app-accessibility-audit.md` dans ton dossier de skills Claude Code :

```bash
# macOS / Linux
mkdir -p ~/.claude/skills
cp mobile-app-accessibility-audit.md ~/.claude/skills/
```

Le skill devient ensuite invocable automatiquement par Claude lorsqu'une tâche d'accessibilité mobile est détectée.

## Utilisation

Décris simplement ton besoin à Claude, par exemple :

- « Audite cet écran SwiftUI pour VoiceOver »
- « Vérifie l'accessibilité de ce composant Compose »
- « Prépare un plan d'actions RGAA pour l'app iOS »

Le skill produit un diagnostic structuré : critères applicables, écarts détectés, correctifs avec snippets de code, plan de vérification (VoiceOver / TalkBack / Dynamic Type / contraste / cibles tactiles).

## Ce que le skill garantit

- Citation systématique de la source normative (HIG, Material, WCAG, RGAA)
- Au moins un test manuel avec technologie d'assistance
- Explication de l'impact utilisateur (cécité, basse vision, trouble moteur, cognitif)
- Priorité aux composants natifs avant les semantics custom
- Vérification iOS **et** Android pour les apps cross-platform

## Licence

MIT
