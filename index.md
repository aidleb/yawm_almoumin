---
layout: default
title: Politique de confidentialité — يوم المؤمن (Yawm Al-Mumin)
---

**Langue :** 🇫🇷 Français | [🇬🇧 English](./en.html) | [🇸🇦 العربية](./ar.html)

# Politique de confidentialité — يوم المؤمن (Yawm Al-Mumin)

*Dernière mise à jour : 09/12/2026*

La présente politique de confidentialité décrit la manière dont l'application mobile **يوم المؤمن (Yawm Al-Mumin)** (ci-après « l'Application »), éditée par **smart.apps365**, collecte, utilise, stocke et protège vos informations personnelles, conformément au Règlement Général sur la Protection des Données (RGPD) et aux exigences de Google Play.

---

## 1. Deux modes d'utilisation

L'Application vous laisse le libre choix entre deux modes de fonctionnement :

- **Mode Invité (stockage local uniquement) :** Aucune donnée d'identité et aucun suivi personnel d'habitudes ne sont envoyés vers nos serveurs ou vers Firebase. Vos journaux d'adoration, préférences de lecture, marque-pages et rappels restent enregistrés exclusivement sur votre appareil.
  *Note concernant le Mushaf :* lorsque vous ouvrez une page du Coran ou un Tafsir pour la première fois, l'Application télécharge le texte coranique certifié depuis des API publiques en lecture seule (de manière strictement anonyme, sans aucun identifiant personnel) puis le met en cache localement pour vos lectures hors ligne ultérieures.
- **Mode Connecté (sauvegarde Cloud avec Google) :** Si vous choisissez volontairement d'activer la sauvegarde Cloud via votre compte Google, votre **consentement explicite** (case à cocher dédiée, non pré-cochée, conformément à l'article 9 du RGPD relatif aux données liées aux convictions religieuses) est requis avant toute connexion ou synchronisation. Si vous passez du Mode Invité au Mode Connecté, vos données locales sont migrées de manière sécurisée vers votre espace Cloud privé.

---

## 2. Données traitées

### A. Informations de compte (uniquement en Mode Connecté)
Via **Google Sign-In (Jetpack Credential Manager)** et **Firebase Authentication** :
- Identifiant technique unique (`UID`), nom d'affichage et adresse e-mail Google.
- Ces informations servent uniquement à vous authentifier, sécuriser l'accès isolé à vos données et afficher votre profil dans l'Application.

### B. Données d'adoration et de suivi personnel saisies par l'utilisateur
Stockées localement sur l'appareil en Mode Invité, et synchronisées sur **Google Cloud Firestore** en Mode Connecté :
- **Prières :** statut quotidien des 5 prières obligatoires et des prières surérogatoires (Rawatib, Duha, Qiyam Al-Layl, Witr).
- **Coran (Wird, Mémorisation et Révision) :** objectifs quotidiens, pages lues, progression et notes personnelles de mémorisation, séries consécutives (streaks) et liste de révision.
- **Invocations et Tasbih :** avancement des Adhkar (réveil, matin, après les prières, soir, sommeil) et compteurs de Tasbih.

### C. Préférences du Mushaf, rappels et métadonnées techniques
- **Préférences du Mushaf :** choix de la lecture (*riwaya* : **Hafs 'an 'Asim** ou **Warsh 'an Nafi'**), thème d'affichage (papier crème, jour, nuit), taille de police, dernière sourate/page consultée (1 à 604) et marque-page unique.
- **Rappels quotidiens locaux :** activation, horaires choisis (Adhkar du matin, du soir, du sommeil et wird du Coran) et option de saut intelligent des rappels déjà accomplis.
- **Métadonnées de conformité et synchronisation :** état d'achèvement de l'écran d'accueil, horodatage de votre consentement explicite RGPD (`gdprConsentGiven`, `gdprConsentTimestamp`), date de dernière activité (`lastActiveAt`) et horodatage de mise à jour (`updatedAt`).

---

## 3. Services tiers et API publiques utilisées

L'Application repose uniquement sur les services suivants :

1. **Google Firebase (Authentication et Cloud Firestore) — uniquement en Mode Connecté :**
   Hébergement et synchronisation sécurisés de votre compte et de vos données personnelles, soumis à la [Politique de confidentialité de Google](https://policies.google.com/privacy).
2. **APIs publiques coraniques (lecture seule, requêtes anonymes) :**
   - **AlQuran.cloud (`api.alquran.cloud`) :** récupération du texte certifié du Mushaf (lecture *Hafs 'an 'Asim*, 604 pages), de l'index des sourates et du *Tafsir Al-Muyassar*.
   - **jsDelivr CDN / fawazahmed0 Quran API (`cdn.jsdelivr.net`, édition certifiée du Complexe du Roi Fahd `ara-quranwarsh`) :** récupération du texte certifié selon la lecture *Warsh 'an Nafi'*.
   - **Protection de votre vie privée :** aucune donnée personnelle (nom, e-mail, UID, historique de prières ou habitudes) n'est jamais transmise à ces API. Comme pour toute connexion HTTPS standard, ces services peuvent traiter techniquement l'adresse IP de la requête selon leur propre politique de confidentialité. Les textes téléchargés sont mis en cache localement (base locale SQLite/Room séparée par *riwaya*) afin d'éviter des appels répétés et permettre la lecture hors ligne.

**Zéro publicité et zéro pistage :**
- L'Application ne contient **aucune publicité** et n'intègre **aucun SDK de suivi publicitaire ou d'analyse comportementale**.
- Vos données ne sont **jamais vendues, louées ni partagées** avec des tiers à des fins commerciales ou marketing.

---

## 4. Autorisations de l'appareil (Android)

L'Application applique le principe de minimisation des autorisations et utilise uniquement :

- **`INTERNET` et `ACCESS_NETWORK_STATE` :** nécessaires pour l'authentification Google, la synchronisation Cloud (en Mode Connecté) et le téléchargement anonyme des pages du Mushaf et du Tafsir.
- **`POST_NOTIFICATIONS` (facultative — Android 13+) :** demandée uniquement si vous activez les rappels quotidiens dans les paramètres. Les notifications sont planifiées et déclenchées **100 % localement** sur votre appareil, sans serveur de notifications push distant.
- **`RECEIVE_BOOT_COMPLETED` :** permet de reprogrammer automatiquement vos rappels locaux après un redémarrage de l'appareil, une mise à jour de l'Application ou un changement de fuseau horaire.

L'Application **n'accède jamais** à votre localisation GPS, caméra, microphone, contacts, SMS, photos ou stockage externe global.

---

## 5. Sécurité des données

- Toutes les communications réseau (Firebase et API publiques coraniques) sont chiffrées en transit via **HTTPS/TLS**.
- Les données stockées sur **Google Cloud Firestore** sont chiffrées au repos et protégées par des règles de sécurité strictes garantissant une isolation totale par utilisateur : seul votre compte authentifié peut lire, modifier ou supprimer ses propres documents.
- L'exportation de vos données utilise un partage sécurisé temporaire (`FileProvider`) sans demander d'autorisation d'accès au stockage de l'appareil.

---

## 6. Conservation et vos droits (RGPD : accès, exportation et suppression)

Vous gardez un contrôle total sur vos données, à tout moment :

- **Droit d'accès et de portabilité (Export JSON) :** depuis l'Application (*الإعدادات ← الخصوصية والبيانات ← تصدير بياناتي*), vous pouvez exporter et enregistrer une copie complète et lisible de vos données au format JSON (en Mode Invité comme en Mode Connecté).
- **Droit à l'effacement immédiat dans l'Application :**
  - *En Mode Invité :* vous pouvez effacer instantanément toutes vos données locales depuis *الإعدادات ← الخصوصية والبيانات*, en vidant les données de l'Application dans les paramètres Android ou en désinstallant l'Application.
  - *En Mode Connecté :* vous pouvez supprimer immédiatement et définitivement votre compte ainsi que l'ensemble de vos données Cloud (Firestore + Firebase Authentication) et locales depuis *الإعدادات ← الخصوصية والبيانات ← حذف الحساب والبيانات نهائياً*.
- **Demande de suppression par e-mail (hors application) :** vous pouvez également demander la suppression complète et définitive de votre compte et de toutes les données associées en écrivant à [smart.apps365.contact@gmail.com](mailto:smart.apps365.contact@gmail.com) depuis l'adresse e-mail liée à votre compte Google. Votre demande sera traitée dans un délai maximum de **30 jours**.
- **Durée de conservation :** vos données locales sont conservées tant que vous ne les supprimez pas ; vos données Cloud sont conservées uniquement tant que votre compte reste actif et sont effacées de façon irréversible dès la suppression du compte.

---

## 7. Confidentialité des enfants

L'Application s'adresse à un public général et ne collecte pas sciemment de données personnelles auprès d'enfants de moins de 13 ans (ou de l'âge minimum légal applicable dans votre pays) sans le consentement d'un parent ou tuteur légal. Si vous pensez qu'un enfant nous a fourni des informations personnelles, veuillez nous contacter afin que nous procédions immédiatement à leur suppression.

---

## 8. Modifications de cette politique

Cette politique de confidentialité peut être mise à jour afin de refléter l'évolution des fonctionnalités de l'Application ou des exigences légales. Toute modification sera publiée sur cette page avec la date de dernière mise à jour actualisée.

---

## 9. Contact

Pour toute question relative à cette politique de confidentialité ou pour exercer vos droits (accès, rectification, portabilité, retrait du consentement ou suppression), vous pouvez contacter l'éditeur :

- **Éditeur :** smart.apps365
- **E-mail :** [smart.apps365.contact@gmail.com](mailto:smart.apps365.contact@gmail.com)
- **Page en ligne :** [https://aidleb.github.io/yawm_almoumin/](https://aidleb.github.io/yawm_almoumin/)
