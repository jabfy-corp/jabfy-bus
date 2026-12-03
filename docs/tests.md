# Tests

## Lancer les tests

```bash
make test
# ou
python3 -m unittest discover -s tests -v
```

100 tests, en moins d'une seconde, sans réseau ni matériel. Sans l'extra `test`, les 5 tests d'API sont sautés : l'installer pour les lancer (`pip install ".[test]"`), comme le fait la CI.

## Ce qui est couvert

Le détail des fichiers de code importés par chaque test est dans la [documentation du code](code/tests.md).

| Fichier | Tests | Ce qui est vérifié |
|---|---|---|
| `test_message.py` | 12 | Validation du message v1.0 (type, adapter, action, confiance, `trust_level`), aller-retour JSON, conservation de la valeur brute, `user_situation` |
| `test_bus.py` | 13 | Motifs d'abonnement, déduplication par `message_id` dans une fenêtre bornée, isolation d'un abonné en erreur, historique |
| `test_verification.py` | 15 | Classification du risque (action et domaine), fenêtres horaires y compris après minuit, policies allow/deny, refus par défaut, niveau de confiance, `correlation_id` |
| `test_admission.py` | 7 | Admission à usage unique, fausse approbation, payload modifié, panne de l'audit ou de l'`authorizer`, journal corrompu |
| `test_execution.py` | 9 | Traduction MQTT et HTTP, protocole ou transport inconnu, audit de l'exécution, contournement de la vérification |
| `test_audit.py` | 7 | Chaînage des hash, détection d'une falsification en mémoire et sur fichier, reprise d'un journal |
| `test_mqtt_adapter.py` | 11 | Jokers `+` et `#`, décodage des payloads, topics non mappés ignorés, écriture refusée en lecture seule |
| `test_zigbee2mqtt.py` | 6 | Un message par expose, inversion de `contact`, payload brut conservé, inventaire du bridge |
| `test_modbus.py` | 9 | Échelle des registres, double opt-in pour l'écriture, registre en panne qui ne bloque pas les autres |
| `test_simulation.py` | 6 | Appareils simulés et pipeline complet en simulation |
| `test_api.py` | 5 | CORS et origines WebSocket (nécessite l'extra `test`) |

## CI

Le workflow `.github/workflows/ci.yml` tourne à chaque pull request vers `main` et à chaque push sur `main` :

1. l'installation de l'extra `test`, puis une vérification que le client de test de FastAPI s'importe : sans elle, une dépendance manquante ferait sauter les tests d'API sans bruit ;
2. les tests, sur Python 3.10, 3.11 et 3.12, tests d'API compris ;
3. la démo `jabfy-bus demo --steps 10`, qui échoue si la lampe ne s'allume pas.

## Écrire un test

- `unittest` de la bibliothèque standard, un fichier par module testé.
- Les clients réseau (MQTT, Modbus, HTTP) sont injectables : un faux client suffit, comme dans `test_mqtt_adapter.py`.
- Une nouvelle action ou un nouveau type de message demande un test de validation et un test de traduction.
- Une règle de sécurité demande aussi le test du cas refusé, pas seulement du cas accepté.
