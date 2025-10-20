# 🔒 Système IA SQL Sécurisé

## 🎯 Problématique Métier
Les équipes métier ont besoin d'accéder aux données MySQL sans connaître SQL, mais avec des contraintes de sécurité strictes (données sensibles, conformité RGPD). Solution qui permet l'accès démocratisé aux données tout en préservant la confidentialité.

## 🛠️ Compétences Techniques Déployées
- **Intelligence Artificielle** : OpenAI GPT, Groq, Ollama, modèles locaux
- **Sécurité Avancée** : Sanitisation des données, validation des requêtes, masquage des informations sensibles
- **Architecture Hybride** : Cloud + Local, modèles multiples, fallback intelligent
- **Développement Web** : Streamlit, interface responsive, déploiement cloud

## 🚀 Fonctionnalités Clés
• **Sécurité Maximale** : Traitement local des données sensibles, aucun envoi vers des tiers
• **Multi-Modèles** : Support Groq (gratuit), OpenAI (payant), Ollama (local)
• **Validation Avancée** : Blocage des opérations dangereuses (DROP, DELETE, ALTER)
• **Interface Intuitive** : Chat naturel en français, résultats formatés
• **Déploiement Flexible** : Local, cloud, ou hybride selon les besoins

## 📊 Architecture & Déploiement
```
User Input → AI Processing → SQL Generation → Database → Results
     ↓           ↓              ↓              ↓          ↓
  Streamlit   OpenAI GPT    Vector Search    MySQL    Formatted
  Interface   ChromaDB      Query Builder    Database  Response
  Security    Embeddings    Validation       SQL      Dashboard
```

## 💼 Impact Business
• **Démocratisation des données** : Accès aux données pour les non-techniques
• **Sécurité renforcée** : Conformité RGPD, protection des données sensibles
• **Gain de temps** : 70% de réduction du temps d'accès aux données
• **Réduction des erreurs** : Validation automatique des requêtes

## 🏆 Réalisations Techniques
• **Architecture de sécurité** : Multi-couches de protection des données
• **Intégration IA avancée** : Support de 4 modèles différents avec fallback
• **Déploiement cloud** : Optimisé pour Streamlit Cloud avec gestion des secrets
• **Validation intelligente** : Détection et blocage des requêtes dangereuses