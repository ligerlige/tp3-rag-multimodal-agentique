# TP 3 — RAG multimodal et agentique

Le notebook extrait le texte et les figures de l’article *Attention Is All You Need*, les indexe avec OpenCLIP et ChromaDB, puis expose la recherche à un agent ReAct avec LangGraph.

## Exécution

1. Ouvrir [le notebook](TP3_RAG_multimodal_agentique.ipynb) dans Jupyter avec Python 3.12. Garder le PDF fourni dans le même dossier.
2. Exécuter la cellule d’installation, puis les cellules dans l’ordre. Le premier chargement d’OpenCLIP télécharge les poids du modèle.
3. Pour activer les appels au modèle réel, définir la variable d’environnement `OPENAI_API_KEY` avant de lancer Jupyter ou utiliser la saisie masquée du notebook.

## Validation

Les sorties locales enregistrées montrent l’extraction des 11 pages, quatre visuels et une réindexation stable à 135 entrées. Le notebook documente le test du graphe ReAct avec un modèle simulé. Les quatre réponses et leurs citations restent à vérifier avec le modèle réel.
