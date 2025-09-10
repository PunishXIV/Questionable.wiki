## General guidelines

All quest paths should have:

* Sequence 0, containing an AcceptQuest step (and optional WalkTo step if navigation fails).
  * This sequence should have `AetheryteShortcut` set to the closest aetheryte, `Fly: true`, and `SkipConditions.AetheryteShortcutIf.InSameTerritory: true`. This helps when a quest is included in a preset list. I often forget this. Please fix.


## Example

```json
{
  "$schema": "https://qstxiv.github.io/schema/quest-v1.json",
  "Author": "Theo,alydev",
  "QuestSequence": [
    {
      "Sequence": 0,
      "Steps": [
        {
          "DataId": 1033710,
          "Position": {
            "X": -607.72107,
            "Y": 65.602394,
            "Z": -412.71082
          },
          "TerritoryId": 813,
          "InteractionType": "AcceptQuest",
          "AetheryteShortcut": "Lakeland - Ostall Imperative",
          "Fly": true,
          "SkipConditions": {
            "AetheryteShortcutIf": {
              "InSameTerritory": true
            }
          },
          "DialogueChoices": [
            {
              "Type": "List",
              "Prompt": "TEXT_BANDWA006_03901_Q1_000_000",
              "Answer": "TEXT_BANDWA006_03901_A1_000_001"
            }
          ]
        }
      ]
    },
    {
      "Sequence": 1,
      "Steps": [
        {
          "DataId": 1033744,
          "Position": {
            "X": -354.5434,
            "Y": 100.1054,
            "Z": -603.7537
          },
          "TerritoryId": 813,
          "InteractionType": "Interact",
          "Fly": true,
          "StopDistance": 1
        }
      ]
    },
    {
      "Sequence": 2,
      "Steps": [
        {
          "DataId": 1033746,
          "Position": {
            "X": -351.36957,
            "Y": 100.1054,
            "Z": -603.60114
          },
          "TerritoryId": 813,
          "InteractionType": "Interact"
        }
      ]
    },
    {
      "Sequence": 3,
      "Steps": [
        {
          "DataId": 1033729,
          "Position": {
            "X": -355.6115,
            "Y": 100.1054,
            "Z": -603.20447
          },
          "TerritoryId": 813,
          "InteractionType": "Interact"
        }
      ]
    },
    {
      "Sequence": 255,
      "Steps": [
        {
          "DataId": 1033710,
          "Position": {
            "X": -607.72107,
            "Y": 65.602394,
            "Z": -412.71082
          },
          "TerritoryId": 813,
          "InteractionType": "CompleteQuest",
          "AetheryteShortcut": "Lakeland - Ostall Imperative",
          "Fly": true,
          "SkipConditions": {
            "AetheryteShortcutIf": {
              "InSameTerritory": true
            }
          }
        }
      ]
    }
  ]
}
```