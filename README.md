# K9Sign
Signeur d'IPA pour iOS, simple et propre. SwiftUI + ZIPFoundation + zsign.

## Générer le projet
- Sur Mac : `brew install xcodegen && xcodegen` puis ouvrir `K9Sign.xcodeproj`.
- Sans Mac : pousse ce dossier sur GitHub, l'action « Build IPA » produit `K9Sign.ipa` (non signé, à sideloader).

## À brancher pour que ça signe vraiment
1. **zsign + OpenSSL** : ajoute les sources de zsign (https://github.com/zhlynn/zsign) et OpenSSL pour iOS dans le projet,
   adapte les `#include` de `ZSignBridge.mm`, puis décommente `OTHER_CFLAGS: -DK9_HAS_ZSIGN=1` dans `project.yml`.
2. **Installation** : `itms-services` exige du HTTPS valide. Mets un `server.p12` (mdp `k9sign`) dans l'app, valide pour
   `InstallServer.host`, avec ce domaine pointant vers 127.0.0.1.
