# Reputation Badge

The reputation badge is a visualisation of the user's dynamic reputation non-tradable (soulbound) non-fungible token (**dNFT** or **dSBT**).

The user's reputation badge could be used for various purposes, such as event tickets and badges, educational certificates and diplomas, copyright verification of books, articles and other works, etc.

## Example of badge (specimen)
 
![specimen](https://github.com/ava-vs/verification/assets/87578795/b04d8299-ceff-49c0-9abd-8dd0d3f4180d)

## Use-cases

Digital certificate with Reputation:
 
![agorapp_sd_uml2](https://github.com/ava-vs/verification/assets/87578795/189e76b3-f084-47eb-8a50-4ff9f678783e)

## JSON Schema

```
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "user": {
      "type": "string",
      "description": "Internet Computer publisher ID (principal)"
    },
    "docId": {
      "type": "integer",
      "description": "Doctoken ID"
    },
    "value": {
      "type": "integer",
      "description": "Reputation change. From 0 to 10",
      "minimum": 0,
      "maximum": 255
    },
    "comment": {
      "type": "string",
      "description": "Comment on the reason for the reputation change"
    }
  },
  "required": [
    "user",
    "docId",
    "value",
    "comment"
  ]
}
``` 

_Coming soon: How to change the dSBT Metadata_ 