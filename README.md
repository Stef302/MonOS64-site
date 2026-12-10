# MonOS64 en ligne

Machine virtuelle x86_64 en WebAssembly ([v86](https://github.com/copy/v86)) qui
démarre `MonOS64.iso` dans le navigateur, sans installation.

Tout est embarqué dans ce dépôt : l'ISO, l'émulateur (`build/libv86.js`,
`build/v86.wasm`) et les BIOS (`bios/seabios.bin`, `bios/vgabios.bin`).

## En local

Un serveur HTTP est nécessaire (un `file://` bloque le chargement de l'ISO) :

```bash
python3 -m http.server 8099
# puis http://localhost:8099/
```

## Limite honnête

v86 n'implémente que le BIOS (SeaBIOS) : on voit la bannière texte du noyau de
démonstration BIOS. Le bureau graphique Rose 1280×800 et le menu de
récupération sont des livrables **UEFI** ; v86 ne les affiche pas.
