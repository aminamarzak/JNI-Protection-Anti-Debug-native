# JNI-Protection-Anti-Debug-native

Présentation
Ce laboratoire prolonge directement le TP précédent sur JNI en ajoutant une couche défensive native destinée à repérer certaines situations anormales d’exécution, comme la présence d’un débogueur attaché au processus ou le chargement de bibliothèques souvent associées à l’instrumentation dynamique. L’objectif pédagogique est de montrer comment une application Android peut déplacer une partie de ses contrôles sensibles dans une bibliothèque native C/C++, où ils sont généralement plus difficiles à analyser et à modifier que dans du code Java classique. Android rappelle que le NDK permet d’intégrer du code C/C++ dans une application, et que JNI sert précisément d’interface entre le code managé Android et le code natif.
Ce laboratoire reste un TP défensif, à réaliser dans un environnement de test autorisé, sur son propre projet de démonstration. L’idée n’est pas de rendre une application “inviolable”, mais d’illustrer des mécanismes de résistance que l’on retrouve dans des applications sensibles, puis d’observer leur comportement lors du débogage et de l’analyse contrôlée.

<img width="280" height="635" alt="image" src="https://github.com/user-attachments/assets/06d7f3e4-a4f9-4d80-8dde-5c7dccca6718" />
