 **Cadre Théorique et Modèle d'Émotions**

L'architecture sémantique de l'ontologie initiale s'appuie sur les théories majeures de la psychologie cognitive :
- Modèle Catégoriel (Ekman / Plutchik) : Structuration des émotions autour de classes pivots (Joie, Tristesse, Colère, Peur, etc.)
- et de leurs relations d'intensité ou de composition.
- Approche Dimensionnelle : Intégration de propriétés de données (Data Properties) pour évaluer la Valence (positive/négative)
-  et l'Activation (intensité de l'état d'éveil) de chaque concept émotionnel.

 **Pipeline d'Enrichissement Automatique**

Le système suit un processus séquentiel strict pour enrichir l'ontologie sans altérer sa cohérence logique :

1. Ingestion du Corpus : Collecte et prétraitement de données textuelles brutes (nettoyage, lemmatisation, tokenisation).
2. Extraction de Candidats : Utilisation de modèles de langage (NLP) et de plongements lexicaux (Word Embeddings) pour
3.  identifier de nouveaux termes ou expressions exprimant une nuance émotionnelle.
4. Calcul de Similarité et Alignement : Mesure de la proximité sémantique entre les termes extraits et les concepts existants de l'ontologie
5.  pour déterminer le meilleur point d'ancrage (ex: création d'une relation `subClassOf`).
6. Peuplement et Validation : Insertion automatique des axiomes dans le fichier OWL via l'API, suivie de l'exécution d'un raisonneur
7.  (HermiT/Pellet) pour garantir l'absence de contradictions logiques.

8.  # Exemples de requêtes d'interrogation** (SPARQL)

Une fois enrichie, l'ontologie peut être interrogée pour extraire des connaissances.
Voici un exemple de requête permettant de lister toutes les sous-classes associées à une émotion négative :

```sparql
PREFIX emo: [http://www.semanticweb.org/ontologies/emotion#](http://www.semanticweb.org/ontologies/emotion#)
PREFIX rdfs: [http://www.w3.org/2000/01/rdf-schema#](http://www.w3.org/2000/01/rdf-schema#)

SELECT ?subEmotion ?label
WHERE {
  ?subEmotion rdfs:subClassOf+ emo:NegativeEmotion .
  ?subEmotion rdfs:label ?label .
}
