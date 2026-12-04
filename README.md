# Durées de conservation des documents d'entreprise (France), avec leurs textes

Référentiel ouvert de **30 durées de conservation** des documents d'une entreprise française : comptabilité,
fiscal, personnel et paie, commercial et banque, société, assurance, immobilier. Chaque ligne donne la durée, son point
de départ, la nature du délai (obligation de conservation ou prescription) et **l'article de loi qui la fixe, avec son
lien Légifrance**.

- Page de référence, tableau lisible et mises à jour : https://decanta.fr/donnees/durees-de-conservation/
- Calcul de l'échéance document par document : https://decanta.fr/outils/duree-de-conservation/
- Politique de conservation de l'entreprise rédigée depuis ce référentiel (PDF ou Word) : https://decanta.fr/outils/politique-de-conservation/
- Modèle de politique de conservation en Markdown, à copier, généré depuis ce référentiel : [modele-politique-de-conservation.md](modele-politique-de-conservation.md)
- Procès-verbal de destruction, qui refuse un lot dont la durée n'est pas échue : https://decanta.fr/outils/proces-verbal-de-destruction/
- Fiche data.gouv.fr du jeu : https://www.data.gouv.fr/datasets/durees-de-conservation-des-documents-dentreprise-avec-leurs-textes
- Textes relus le 17/11/2026 ; documents fiscaux : 6 ans, 10 ans pour ceux dont le délai expire après
  le 1er janvier 2027 (art. L102 B du livre des procédures fiscales) : https://decanta.fr/documents-fiscaux-10-ans-2027/

## Fichiers

| Fichier | Contenu |
|---|---|
| `durees-de-conservation.csv` | UTF-8, une ligne par document, champs entre guillemets |
| `durees-de-conservation.json` | mêmes lignes, avec la licence et la date de relecture |
| `modele-politique-de-conservation.md` | politique de conservation en 7 articles (champ, responsable, durées avec leurs textes, données personnelles, échéance, gel des destructions, tri annuel), à copier et remplir |

Les mêmes fichiers sont servis à jour sur https://decanta.fr/donnees/durees-de-conservation.csv et
https://decanta.fr/donnees/durees-de-conservation.json.

## Le tableau

| Document | Durée | Compté depuis | Texte |
|---|---|---|---|
| Livres et registres comptables | 10 ans | clôture de l'exercice | [Art. L123-22 du code de commerce](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000006219327) |
| Pièces justificatives comptables | 10 ans | clôture de l'exercice | [Art. L123-22 du code de commerce](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000006219327) |
| Comptes annuels | 10 ans | clôture de l'exercice | [Art. L123-22 du code de commerce](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000006219327) |
| Documents fiscaux | 10 ans si le délai expire après le 01/01/2027, sinon 6 ans | dernière opération mentionnée, ou date d'établissement du document | [Art. L102 B du livre des procédures fiscales, version au 01/01/2027](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000041471233/2027-01-01) ; [Art. L102 B du livre des procédures fiscales, version en vigueur](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000041471233) |
| Documents fiscaux en cas d'activité occulte | 10 ans | dernière opération mentionnée, ou date d'établissement du document | [Service Public Entreprendre, fiche F10029 : « Les délais sont portés à 10 ans en cas d'activité occulte »](https://entreprendre.service-public.gouv.fr/vosdroits/F10029) |
| Double du bulletin de paie | 5 ans | date du bulletin | [Art. L3243-4 du code du travail](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000020625846) |
| Bulletin de paie électronique, disponibilité pour le salarié | 50 ans, ou jusqu'à l'âge de mise à la retraite d'office plus 6 ans | émission du bulletin | [Art. D3243-8 du code du travail](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000033627046) |
| Contrats de travail, salaires, primes, indemnités | 5 ans | fin du contrat ou date du versement | [Art. 2224 du code civil](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000019017112) |
| Registre unique du personnel | 5 ans | départ du salarié | [Art. R1221-26 du code du travail](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000031392972) |
| Charges sociales | 3 ans | fin de l'année civile au titre de laquelle les cotisations sont dues | [Art. L244-3 du code de la sécurité sociale](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000033713008) |
| Décompte des horaires et des astreintes | 1 an | date du décompte | [Art. D3171-16 du code du travail](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000033515983) |
| Décompte des jours de travail au forfait | 3 ans | date du décompte | [Art. D3171-16 du code du travail](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000033515983) |
| Déclaration d'accident du travail | 5 ans | date de la déclaration | [Art. D4711-3 du code du travail, cité par la fiche F10029 de Service Public Entreprendre](https://entreprendre.service-public.gouv.fr/vosdroits/F10029) |
| Observations et mises en demeure de l'inspection du travail, vérifications et contrôles du CSE | 5 ans | date du document | [Art. D4711-3 du code du travail, cité par la fiche F10029 de Service Public Entreprendre](https://entreprendre.service-public.gouv.fr/vosdroits/F10029) |
| Document unique d'évaluation des risques professionnels (DUERP) | 40 ans | élaboration de chaque version | [Art. R4121-4 du code du travail, cité par la fiche F35360 de Service Public Entreprendre : « conservé par l'employeur pendant une période de 40 ans à compter de son élaboration »](https://entreprendre.service-public.gouv.fr/vosdroits/F35360) |
| Contrats et correspondance commerciale | 5 ans | date du document | [Art. L110-4 du code de commerce](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000027725867) |
| Documents bancaires | 5 ans | date du document | [Art. L110-4 du code de commerce](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000027725867) |
| Contrat électronique avec un consommateur, à partir de 120 € | 10 ans | livraison ou exécution de la prestation | [Art. L213-1 du code de la consommation](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000032226994) ; [Art. D213-1 du code de la consommation](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000032807208) ; [Art. D213-2 du code de la consommation](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000032807210) |
| Garantie des biens ou services fournis au consommateur | 2 ans | fourniture du bien ou du service | [Art. L218-2 du code de la consommation, cité par la fiche F10029 de Service Public Entreprendre](https://entreprendre.service-public.gouv.fr/vosdroits/F10029) |
| Déclaration en douane | 3 ans | date de la déclaration | [Règlement (UE) n° 952/2013, code des douanes de l'Union, cité par la fiche F10029 de Service Public Entreprendre](https://eur-lex.europa.eu/eli/reg/2013/952/oj) |
| Propriété intellectuelle : brevet, marque, dessin et modèle | 5 ans | fin de la protection | [Art. 2224 du code civil, cité par la fiche F10029 de Service Public Entreprendre](https://entreprendre.service-public.gouv.fr/vosdroits/F10029) |
| Dossier d'un avocat | 5 ans | fin du mandat | [Art. 2225 du code civil, cité par la fiche F10029 de Service Public Entreprendre](https://entreprendre.service-public.gouv.fr/vosdroits/F10029) |
| Statuts d'une société, d'un GIE ou d'une association | 5 ans | perte de la personnalité morale ou radiation du RCS | [Art. 2224 du code civil](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000019017112) |
| Police d'assurance | 2 ans | résiliation du contrat | [Art. L114-1 du code des assurances](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000044607740) |
| Contrat d'acquisition ou de cession immobilière | 30 ans | date de l'acte | [Art. 2227 du code civil](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000019017108) |
| Traité de fusion et actes liés au fonctionnement de la société | 5 ans | date de l'acte | [Service Public Entreprendre, fiche F10029](https://entreprendre.service-public.gouv.fr/vosdroits/F10029) |
| Registres de titres et des procès-verbaux d'assemblées et de conseils | 5 ans | fin de l'utilisation du registre | [Service Public Entreprendre, fiche F10029](https://entreprendre.service-public.gouv.fr/vosdroits/F10029) |
| Feuilles de présence et pouvoirs des assemblées | 3 derniers exercices | clôture de l'exercice | [Art. L225-117 du code de commerce, cité par la fiche F10029 de Service Public Entreprendre](https://entreprendre.service-public.gouv.fr/vosdroits/F10029) |
| Rapports du gérant ou du conseil d'administration | 3 derniers exercices | clôture de l'exercice | [Art. L225-117 du code de commerce, cité par la fiche F10029 de Service Public Entreprendre](https://entreprendre.service-public.gouv.fr/vosdroits/F10029) |
| Rapports des commissaires aux comptes | 3 derniers exercices | clôture de l'exercice | [Art. L225-117 du code de commerce, cité par la fiche F10029 de Service Public Entreprendre](https://entreprendre.service-public.gouv.fr/vosdroits/F10029) |

## Licence

[Licence Ouverte / Open Licence version 2.0](https://www.etalab.gouv.fr/licence-ouverte-open-licence/) (Etalab) :
réutilisation libre, y compris commerciale, en citant la source « Decanta, decanta.fr ».

## Avertissement

Information générale, pas un avis juridique. Chaque durée renvoie à son texte sur Légifrance ; un cas particulier se tranche avec un expert-comptable ou un avocat.

## Qui publie

[Decanta](https://decanta.fr/), logiciel d'archivage pour le serveur de fichiers Windows des PME, qui classe chaque fichier
par nature et applique ces durées. Une erreur, un texte qui a changé : ouvrez une *issue*.
