---
name: mobile-app-accessibility-audit
description: Assister la conception, l'audit et la correction d'ecrans et composants d'applications mobiles (iOS et Android) pour atteindre la conformite accessibilite en s'appuyant sur les guidelines Apple (HIG Accessibility), Material Design (Android Accessibility) et les criteres WCAG 2.2 / RGAA applicables au mobile.
---

# Mobile Accessibility - iOS & Android

Skill pour produire des recommandations, correctifs et checklists d'accessibilite sur applications mobiles natives (SwiftUI / UIKit / Jetpack Compose / Android Views) et hybrides (React Native, Flutter), avec traces de verification.

## Quand utiliser ce skill

- Conception d'un nouvel ecran ou composant mobile
- Revue de code iOS (Swift/SwiftUI/UIKit) ou Android (Kotlin/Compose/XML)
- Audit d'accessibilite d'un parcours utilisateur mobile
- Correction d'ecarts detectes par QA, store review (Apple/Google) ou audit externe
- Preparation d'une declaration d'accessibilite (RGAA mobile) et plan d'actions
- Validation avant soumission App Store / Google Play

## Sources normatives (a utiliser en priorite)

### Apple (iOS / iPadOS)
- Apple HIG - Accessibility: https://developer.apple.com/design/human-interface-guidelines/accessibility
- Accessibility for UIKit: https://developer.apple.com/documentation/uikit/accessibility_for_uikit
- Accessibility for SwiftUI: https://developer.apple.com/documentation/swiftui/view-accessibility
- Accessibility Inspector (Xcode)

### Google (Android)
- Material Design - Accessibility: https://m3.material.io/foundations/accessible-design/overview
- Android Accessibility guide: https://developer.android.com/guide/topics/ui/accessibility
- Jetpack Compose accessibility: https://developer.android.com/jetpack/compose/accessibility
- Accessibility Scanner (Google Play)

### Normes transverses
- WCAG 2.2 (niveau AA): https://www.w3.org/TR/WCAG22/
- RGAA - volet mobile (criteres transposables): https://accessibilite.numerique.gouv.fr/
- EN 301 549 (chapitre 11 logiciel mobile)

## Entree attendue

### Informations minimales

- Contexte: ecran, composant, parcours, ou user story
- Plateforme(s): iOS, Android, ou cross-platform (preciser framework: SwiftUI, UIKit, Compose, RN, Flutter)
- Niveau cible: WCAG AA / RGAA / conformite store
- Extraits utiles: code (Swift/Kotlin/JSX/Dart), captures, enregistrements

### Informations optionnelles

- Versions minimales cibles (ex: iOS 17+, Android 11+)
- Outils deja utilises (Accessibility Inspector Xcode, Accessibility Scanner, axe DevTools Mobile)
- Technologies d'assistance cibles (VoiceOver, TalkBack, Switch Control, Voice Control)
- Contraintes design system (Apple SF Symbols, Material Components)

## Procedure de travail

### 1. Cadrer le besoin et le perimetre

- Identifier la fonctionnalite et les gestes/interactions (tap, long press, swipe, drag)
- Distinguer les etats: repos, focus clavier/switch, selected, disabled, loading, erreur
- Identifier le contenu dynamique (toasts, snackbars, alerts, sheets, push notifications)
- Reperer les contenus non-texte (icones, images, graphiques, videos)

### 2. Mapper les exigences applicables

**Categories mobiles (communes iOS/Android)**

1. Alternatives textuelles (accessibilityLabel / contentDescription)
2. Roles et traits (accessibilityTraits / Role in Compose / accessibilityRole RN)
3. Hierarchie et regroupement (accessibilityElement, mergeDescendants, importantForAccessibility)
4. Focus et ordre de lecture (accessibilitySortPriority, traversalIndex)
5. Contraste et taille de texte (Dynamic Type / fontScale, color contrast 4.5:1 texte courant)
6. Cibles tactiles (min 44x44pt iOS, 48x48dp Android)
7. Gestes alternatifs (pas uniquement swipe/drag custom sans alternative)
8. Annonces dynamiques (UIAccessibility.post / LiveRegion / accessibilityLiveRegion)
9. Formulaires et saisie (labels, erreurs, keyboardType, autocomplete)
10. Media (sous-titres, transcriptions, audiodescription)
11. Mouvement et animation (Reduce Motion / Remove animations)
12. Orientation et adaptation (portrait/paysage, split screen, Stage Manager)
13. Navigation (headings, landmarks, back gesture, deep links)
14. Notifications systeme et Live Activities (accessibles au lecteur d'ecran)

### 3. Produire des corrections concretes

**iOS (SwiftUI / UIKit)**

- Privilegier les composants natifs (`Button`, `Toggle`, `Picker`, `NavigationStack`) qui exposent role/etat automatiquement
- Utiliser `.accessibilityLabel()`, `.accessibilityHint()`, `.accessibilityValue()`, `.accessibilityAddTraits()` sur les vues custom
- Regrouper avec `.accessibilityElement(children: .combine)` pour les cartes/rows
- Gerer Dynamic Type avec `Font.body`, `@ScaledMetric`, eviter les tailles en points fixes
- Respecter Reduce Motion via `@Environment(\.accessibilityReduceMotion)`
- VoiceOver: annoncer les changements avec `UIAccessibility.post(notification: .announcement, argument:)`
- Cibles tactiles: 44x44pt minimum (HIG)

**Android (Compose / Views)**

- Utiliser les composants Material 3 qui cablent les semantics (`Button`, `Switch`, `NavigationBar`)
- Sur Compose: `Modifier.semantics { contentDescription = "..."; role = Role.Button; stateDescription = "..." }`
- Sur Views: `android:contentDescription`, `android:importantForAccessibility`, `labelFor` pour les `EditText`
- `mergeDescendants = true` pour regrouper row/card
- Respecter fontScale (sp, pas dp pour le texte), tester a 200%
- TalkBack: annoncer avec `AccessibilityManager.interrupt()` + `Modifier.semantics { liveRegion = LiveRegionMode.Polite }`
- Cibles tactiles: 48x48dp minimum (Material), `Modifier.minimumInteractiveComponentSize()`

**Regles transverses**

- Ne jamais porter une information uniquement par la couleur (ajouter icone/texte/pattern)
- Indicateur de focus visible pour claviers externes et Switch Control
- Gestes complexes: fournir toujours un bouton alternatif (ex: swipe-to-delete + bouton Supprimer)
- Contenu masque visuellement mais presente au lecteur: verifier coherence

### 4. Verifier et documenter les preuves

**Tests automatises**

- iOS: Accessibility Inspector (Xcode) + Audit, XCTest `XCUIApplication.performAccessibilityAudit()` (iOS 17+)
- Android: Accessibility Scanner, `espresso-accessibility` (`AccessibilityChecks.enable()`)
- Cross-platform: axe DevTools Mobile, Appium a11y plugin

**Tests manuels**

- VoiceOver (iOS): parcours complet a l'aveugle, rotor, navigation par titres
- TalkBack (Android): exploration tactile, gestes de navigation, lecture lineaire
- Clavier externe / Switch Control / Voice Control
- Dynamic Type / fontScale au maximum (accessibility sizes)
- Reduce Motion / Remove animations actives
- Mode sombre + contraste augmente (Increase Contrast / High contrast text)

**Tracabilite**

Pour chaque ecart: critere (WCAG/RGAA/HIG/Material), plateforme, severite, correctif, statut.

## Format de sortie attendu

```md
## Diagnostic accessibilite mobile

### Resume
- Perimetre: <ecran/composant/parcours>
- Plateforme(s): iOS <version> / Android <API level>
- Framework: <SwiftUI|UIKit|Compose|RN|Flutter>
- Statut: Conforme / Partiellement conforme / Non conforme
- Risque utilisateur: Faible / Moyen / Eleve

### Criteres applicables
- <HIG/Material/WCAG x.x.x>: <statut> - <justification>
- <HIG/Material/WCAG x.x.x>: <statut> - <justification>

### Ecarts detectes

1. <ecart>
- Plateforme: iOS / Android / Les deux
- Reference: <HIG Accessibility | Material a11y | WCAG 2.2 x.x.x | RGAA x.x>
- Impact: <qui est bloque et pourquoi - ex: utilisateur VoiceOver ne percoit pas l'etat actif du toggle>
- Correctif propose: <action precise>
- Exemple de code:
  ```swift
  // ou kotlin / jsx / dart
  ```

### Plan de verification
- [ ] VoiceOver (iOS) / TalkBack (Android) parcours complet
- [ ] Dynamic Type / fontScale 200%
- [ ] Contraste verifie (4.5:1 texte, 3:1 UI)
- [ ] Cibles tactiles >= 44pt / 48dp
- [ ] Reduce Motion / Remove animations
- [ ] Clavier externe / Switch Control
- [ ] Mode sombre + contraste augmente
- [ ] Audit automatise (Accessibility Inspector / Scanner)

### Decision
- Pret pour recette accessibilite: Oui/Non
- Points bloquants restants: <liste courte>
```

## Contraintes obligatoires

### MUST

1. Toujours citer la source normative (HIG, Material, WCAG, RGAA) pour chaque recommandation.
2. Toujours proposer au moins un test manuel avec technologie d'assistance (VoiceOver ou TalkBack).
3. Toujours expliquer l'impact utilisateur (cecite, basse vision, trouble moteur, trouble cognitif), pas uniquement technique.
4. Toujours privilegier les composants natifs de la plateforme avant d'ajouter des semantics custom.
5. Pour les apps cross-platform, verifier le rendu sur iOS ET Android (les semantics ne sont pas 1:1).

### MUST NOT

1. Ne pas masquer des elements au lecteur d'ecran (`accessibilityHidden` / `importantForAccessibility="no"`) sans justification.
2. Ne pas remplacer un composant natif (Button, Toggle) par une vue custom sans re-cabler role/etat/traits.
3. Ne pas s'appuyer uniquement sur la couleur (erreurs en rouge sans icone/texte).
4. Ne pas imposer des gestes complexes (swipe, long press, pinch) sans alternative accessible.
5. Ne pas utiliser de tailles de police en points/dp fixes pour du texte courant (ignorer Dynamic Type / fontScale).
6. Ne pas annoncer "accessible" sans preuves VoiceOver/TalkBack documentees.

## Checklist rapide mobile

### Structure et semantique
- [ ] Chaque controle a un `accessibilityLabel` / `contentDescription` significatif
- [ ] Les roles/traits sont corrects (button, header, adjustable, selected)
- [ ] Les regroupements logiques (cards, list rows) sont fusionnes pour le lecteur d'ecran
- [ ] Ordre de lecture coherent avec l'ordre visuel

### Interaction
- [ ] Cibles tactiles >= 44x44pt (iOS) / 48x48dp (Android)
- [ ] Gestes custom ont une alternative simple (bouton)
- [ ] Focus visible pour clavier externe et Switch Control
- [ ] Retour focus coherent apres fermeture de modale/sheet

### Texte et couleur
- [ ] Dynamic Type / fontScale respecte (pas de troncature a taille max)
- [ ] Contraste texte 4.5:1 (3:1 pour large text et composants UI)
- [ ] Information jamais portee uniquement par la couleur

### Contenu dynamique
- [ ] Toasts/snackbars/alerts annonces au lecteur d'ecran
- [ ] Loading states annonces (`accessibilityLiveRegion` / `.announcement`)
- [ ] Erreurs de formulaire reliees au champ et annoncees

### Media et mouvement
- [ ] Videos avec sous-titres et/ou transcription
- [ ] Images informatives avec description, decoratives ignorees
- [ ] Reduce Motion / Remove animations respecte (pas d'auto-play, pas de parallax bloquant)

### Langue et internationalisation
- [ ] Langue principale declaree (iOS: `Info.plist` CFBundleDevelopmentRegion, `accessibilityLanguage`; Android: `android:locale`)
- [ ] Changements de langue inline annonces

### Specifique iOS
- [ ] VoiceOver rotor fonctionnel (headings, form controls, links)
- [ ] Support Voice Control (noms des controles prononcables)
- [ ] Support Switch Control (navigation sequentielle complete)

### Specifique Android
- [ ] TalkBack exploration tactile + gestes de navigation fonctionnels
- [ ] Service `AccessibilityServices` compatible (Select to Speak, Live Caption)
- [ ] `stateDescription` utilise pour les etats (preferable a contentDescription pour l'etat)

## Bonnes pratiques

- Donner des exemples de correction minimaux directement applicables (snippets Swift/Kotlin/JSX).
- Prioriser les ecarts bloquants: inaccessibles au lecteur d'ecran, pieges de focus, gestes sans alternative.
- Pour les apps hybrides, rappeler les divergences iOS/Android sur les semantics equivalents.
- En cas d'incertitude sur la version OS ou le framework, demander avant de conclure.
- Rappeler que les stores (Apple App Review, Google Play) peuvent rejeter une app pour defauts d'accessibilite graves.

## Equivalences rapides (cheat sheet)

| Concept | iOS (SwiftUI) | iOS (UIKit) | Android (Compose) | Android (Views) |
|---|---|---|---|---|
| Label | `.accessibilityLabel()` | `accessibilityLabel` | `contentDescription` in `semantics` | `android:contentDescription` |
| Hint | `.accessibilityHint()` | `accessibilityHint` | `onClickLabel` / custom action | `tooltipText` |
| Role | `.accessibilityAddTraits(.isButton)` | `accessibilityTraits` | `Role.Button` in `semantics` | inferred from widget |
| Etat | `.accessibilityValue()` | `accessibilityValue` | `stateDescription` | `AccessibilityNodeInfo.setStateDescription` |
| Masquer | `.accessibilityHidden(true)` | `isAccessibilityElement = false` | `invisibleToUser()` | `importantForAccessibility="no"` |
| Regrouper | `.accessibilityElement(children: .combine)` | `shouldGroupAccessibilityChildren` | `mergeDescendants = true` | `importantForAccessibility` parent |
| Live region | `.accessibilityAddTraits(.updatesFrequently)` + post | `UIAccessibility.post` | `liveRegion = LiveRegionMode.Polite` | `accessibilityLiveRegion` |
| Min target | 44x44pt | 44x44pt | `minimumInteractiveComponentSize()` 48dp | 48x48dp |

## Metadonnees

- Version: 1.0.0
- Derniere mise a jour: 2026-04-23
- Base sur: rgaa-accessibilite v1.1.0
- Tags: #accessibilite #a11y #mobile #ios #android #voiceover #talkback #hig #material
