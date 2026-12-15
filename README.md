# Nintendo Switch parental controls — correctif API v3 (temporaire)

Remplacement **temporaire** de l'intégration officielle
[`nintendo_parental_controls`](https://www.home-assistant.io/integrations/nintendo_parental_controls)
de Home Assistant Core, en attendant que le correctif y soit intégré.

## Pourquoi
Depuis le 14.12.2026 (~03:05 UTC), Nintendo répond `HTTP 400 update_required` sur
`/v2/actions/user/fetchOwnedDevices` : l'intégration ne démarre plus
([home-assistant/core#198182](https://github.com/home-assistant/core/issues/198182)).
Le correctif est dans la bibliothèque
[`pynintendoparental` 2.7.2](https://github.com/pantherale0/pynintendoparental/releases/tag/2.7.2)
([PR #166](https://github.com/pantherale0/pynintendoparental/pull/166) : endpoints v3).

## Ce qui change par rapport à HA Core 2026.12.2
Code **identique** à `homeassistant/components/nintendo_parental_controls` de la
version 2026.12.2 (traductions comprises), sauf :
1. `manifest.json` : `pynintendoparental==2.7.2` (au lieu de 2.7.1), `version` ajoutée ;
2. `entity.py` : `firmwareVersion` et `serialNumber` lus avec `.get()` (l'API v3 ne
   renvoie plus `firmwareVersion`, ce qui faisait échouer la création des entités).

Limites connues (cf. PR #166) : lecture testée ; actions d'écriture (heure du coucher,
limites) non testées par l'auteur du correctif ; `last_sync` vide avec l'API v3.

## Quand le supprimer
Dès qu'une version de Home Assistant embarque `pynintendoparental` ≥ 2.7.2 et le
correctif d'`entity.py` : désinstaller ce dépôt (Marketplace), redémarrer — HA reprend
son intégration officielle.

## Licence
Code issu de Home Assistant Core, sous licence Apache 2.0 (voir `LICENSE`).
