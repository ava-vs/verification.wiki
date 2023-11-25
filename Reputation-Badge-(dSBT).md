# Reputation Badge

The reputation badge is a visualisation of the user's dynamic reputation non-tradable (soulbound) non-fungible token (**dNFT** or **dSBT**).

The user's reputation badge could be used for various purposes, such as event tickets and badges, educational certificates and diplomas, copyright verification of books, articles and other works, etc.

## Example of badge (specimen)
 
![specimen](https://github.com/ava-vs/verification/assets/87578795/b04d8299-ceff-49c0-9abd-8dd0d3f4180d)

## Use-cases

Digital certificate with Reputation:
 
![agorapp_sd_uml2](https://github.com/ava-vs/verification/assets/87578795/189e76b3-f084-47eb-8a50-4ff9f678783e)

## JSON Schema for Event

```
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "eventType": {
      "type": "string",
      "enum": [
        "CreateEvent",
        "BurnEvent",
        "CollectionCreatedEvent",
        "CollectionUpdatedEvent",
        "CollectionDeletedEvent",
        "AddToCollectionEvent",
        "RemoveFromCollectionEvent",
        "InstantReputationUpdateEvent",
        "AwaitingReputationUpdateEvent",
        "NewRegistrationEvent",
        "FeedbackSubmissionEvent",
        "Unknown"
      ]
    },
    "topics": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "name": {
            "type": "string"
          },
          "value": {
            "type": "string",
            "contentEncoding": "base64"
          }
        },
        "required": [
          "name",
          "value"
        ]
      }
    },
    "tokenId": {
      "type": [
        "integer",
        "null"
      ]
    },
    "owner": {
      "type": [
        "string",
        "null"
      ]
    },
    "metadata": {
      "type": [
        "array",
        "null"
      ],
      "items": {
        "type": "array",
        "items": [
          {
            "type": "string"
          },
          {
            "type": "string",
            "contentEncoding": "base64"
          }
        ],
        "minItems": 2,
        "maxItems": 2
      }
    },
    "creationDate": {
      "type": [
        "integer",
        "null"
      ]
    }
  },
  "required": [
    "eventType",
    "topics"
  ]
}

``` 

_Coming soon: How to change the dSBT Metadata_ 