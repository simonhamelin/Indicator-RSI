# Indicateur RSI avec alertes (MetaTrader 5)

Indicateur RSI avec alertes pour MetaTrader 5, écrit en MQL5. Ce dépôt (août 2024) reprend l'indicateur « RSI With Alert » d'EarnForex, version 1.05 ([EarnForex/RSI-with-Alert](https://github.com/EarnForex/RSI-with-Alert), licence [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)), avec ses fichiers `Include` et son icône. Seule modification : les notifications (`EnableNotify`, `SendApp`) sont activées par défaut.

## Fonctionnalités

- RSI dans une fenêtre séparée, avec période, prix appliqué et niveaux de surachat (70) et de survente (30) réglables.
- Signal quand le RSI sort des limites ou quand il y revient (au choix), sur la bougie en cours ou sur la dernière bougie close.
- Alerte MetaTrader, notification mobile et e-mail, activables séparément.
- Flèches d'achat et de vente dessinées sur le graphique (code, taille et couleur réglables).

## Points techniques (code d'origine EarnForex)

- RSI calculé par le terminal (`iRSI`) et lu avec `CopyBuffer`, sur les 500 dernières bougies au plus (`BarsToScan`).
- Notifications par les fonctions natives `Alert`, `SendNotification` et `SendMail`, avec message d'erreur si l'envoi échoue.
- Flèches de signal créées comme objets graphiques (`ObjectCreate`, `OBJ_ARROW`).
- Codes d'erreur MT5 traduits en texte dans `Include/MQLTA ErrorHandling.mqh`.

## Arborescence

```
Indicators/MQLTA MT5 RSI With Alert.mq5   # l'indicateur
Include/MQLTA ErrorHandling.mqh           # messages d'erreur MT5
Include/MQLTA Utils.mqh                   # fonctions utilitaires
Files/EF-Icon-64x64px.ico                 # icône de l'indicateur
```

## Installation

1. Dans MetaTrader 5, ouvrez le dossier de données (Fichier > Ouvrir le dossier des données), puis le dossier `MQL5`.
2. Copiez `Indicators/`, `Include/` et `Files/` dans les dossiers du même nom sous `MQL5`.
3. Ouvrez `MQLTA MT5 RSI With Alert.mq5` dans MetaEditor et compilez-le (F7).
4. Faites glisser l'indicateur sur un graphique et réglez ses paramètres.

## Licence

Code d'EarnForex sous licence Apache 2.0 ; voir le dépôt d'origine.
