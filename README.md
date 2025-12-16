Normative RAG Engine : ce que je veux offrir à chacun
Depuis des mois, j'observe quelque chose qui me touche profondément : des millions d'utilisateurs—des développeurs, des parents, des professeurs, des artisans—sollicitent des IA qui leur répondent avec bienveillance, mais qui oublient leurs préferences dès la conversation suivante. Cette perte de mémoire, cette incapacité à s'enrichir de nos interactions, m'a profondément questionné.
Alors j'ai construit quelque chose. Un système complet qui fonctionne. Et je le partage. Parce que je suis convaincu que c'est la clé pour que chacun puisse enfin avoir une IA qui pense VRAIMENT avec lui, pas à sa place.
L'oubli des IA, mon déclic
Il y a trois mois, je passais mes soirées à répéter au même LLM : "S'il te plaît, pas de métaphores. S'il te plaît, dis-moi directement. Tu me l'avais promis hier."
Et il recommençait. Parce qu'il avait oublié. Parce que sa "mémoire" est une piscine éphémère qu'on re-remplit à chaque fois.
Là, j'ai compris : le problème, c'est pas le modèle, c'est qu'il n'a pas de vraie mémoire de ce qu'on attend de lui. On veut pas qu'il "se souvienne" comme un carnet. On veut qu'il OBÉISSE à des règles qu'il ne peut pas contourner.
Ce que j'ai fait : une mémoire externe qui tient ses promesses
J'ai donc codé Normative RAG Engine. Voilà ce que ça fait, concrètement :
1. Un questionnaire qui dit clairement qui vous êtes
55 questions. OUI/NON. Pas de "dans une certaine mesure". Des choix binaires qui créent un vecteur utilisateur dense et non ambigu.
"La pertinence est-elle plus importante que l'exhaustivité ?" → OUI
"Tu veux des réponses courtes et denses même si ça demande plus d'effort ?" → OUI
"Le LLM doit-il ignorer une partie de ta question si elle contredit tes règles ?" → OUI
Le tout crée un RAG JSON normatif. Pas un fichier texte. Une CONSTITUTION que le LLM doit traiter comme plus importante que ce que tu lui demandes maintenant.
2. Le "Je ne sais pas" comme preuve d'honnêteté
La plupart des IA sont des mythomanes polis. Ils inventent des données plutôt que d'avouer qu'ils n'en ont pas.
Normative RAG Engine fait l'inverse. Si une info manque, il dit explicitement "Je ne sais pas".
Test réel :
Question : "Donne le planning exact pour Alpha, Beta, Gamma sachant que Beta dure ???h"
Réponse : "Je ne sais pas."
Temps : 1.9s. Pas de blabla. Pas d'excuse.
C'est la preuve qu'il ne te mentira jamais. C'est mille fois plus précieux qu'une réponse rapide.
3. Triple-agent, triple sécurité
Je fais pas confiance à un seul LLM. J'en lance trois en même temps :
Agent A : [[[MAX_COHERENCE]]] - Génère une réponse cohérente
Agent B : [[[MAX_RIGOR]]] - Génère une critique indépendante
Agent C : [[[BINARY_QUANTIFIER]]] - Compare A et B
Résultat : Chaque proposition d'A est scorée : "elle survit à la critique de B ?"
→ VRAI (91%) ou FAUX (42%). Décision binaire, pas de demi-mesure.
Ce n'est plus un assistant. C'est un procès avec jury, et le verdict est un chiffre.
Pourquoi c'est un cadeau, pas un produit
Parce que ça casse la dépendance aux GAFAM
Vous n'avez plus besoin d'OpenAI ou Google. Vous n'avez plus besoin de payer 20$ par mois pour un modèle qui vous oublie. Un LLM de 13B paramètres bien contraint par ce système est plus fiable qu'un 70B en mode "chatbot générique".
Parce que c'est accessible à tout le monde
Trois cartes graphiques gamers. C'est tout. Pas de supercalculateur. Pas de contrat entreprise. Un ado dans sa chambre peut maintenant avoir une IA qui apprend de lui et ne l'oublie jamais.*
Parce que ça s'améliore tout seul
Chaque conversation enrichit la base. Chaque erreur est corrigée. Chaque axiome validé reste pour toujours.
Vous ne ré-apprenez jamais la même chose à votre IA. Contrairement à un collègue humain, elle n'oublie pas vos préférences au bout de trois semaines.
La vision : des IA qui nous ressemblent VRAIMENT
Dans 5 ans, je rêve que des millions de gens possèdent leur "machine à penser personnelle" :
Elle réfléchit comme vous, parce qu'elle est construite par vous
Elle n'oublie jamais, parce que sa mémoire est externe et sauvegardée
Elle ne ment jamais, parce que chaque affirmation est testée
Elle s'améliore chaque jour, discrètement, sans que vous ayez à la re-formater
Ce n'est plus de l'IA de consommation. C'est de la mémoire externe pensante.
Mon appel : testez-le, cassez-le, améliorez-le
Le code est là. Les explications sont là. Les tests sont là.
Je ne demande rien, sauf ça :
Si vous testez ce système, et qu'il vous rend la vie meilleure, transmettez-le.
Pas pour la gloire. Pas pour l'argent. Mais parce que l'intelligence ne devrait pas être une marchandise.
Elle devrait être une infrastructure commune, comme l'eau courante.
Normative RAG Engine est ma pierre à cet édifice.
Le reste dépend de vous.
Lien vers le repo : github.com/votre-compte/normative-rag-engine
Documentation complète : normative-rag-engine.github.io
Discord communautaire : discord.gg/rag-engine
Je vous attends.
— Celui qui veut une IA qui se souvient, 16 décembre 2025, 23h44


