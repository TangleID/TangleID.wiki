### Resolve Identifier from Tangle

Resolve the Identifier from Tangle.

```
GET /api/did/:did
```

#### Sample Response

```json
{
  "@context": [
    "https://w3id.org/did/v1",
    "https://w3id.org/security/v2"
  ],
  "id": "did:tangle:5iAEsDp78nquj69oGeV8R9zV5YTkytQogwJC7fW8YQYSqxgz3Fha5zMbELujvh6gWoLR8U2UD",
  "publicKey": [
    {
      "id": "did:tangle:5iAEsDp78nquj69oGeV8R9zV5YTkytQogwJC7fW8YQYSqxgz3Fha5zMbELujvh6gWoLR8U2UD#keys-1",
      "type": "RsaVerificationKey2018",
      "controller": "did:tangle:5iAEsDp78nquj69oGeV8R9zV5YTkytQogwJC7fW8YQYSqxgz3Fha5zMbELujvh6gWoLR8U2UD",
      "publicKeyPem": "-----BEGIN PUBLIC KEY-----\nMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAy15Ep4bglh0pYbnWsDr5\n4akhlljsE/Or1qbMj89ADoUZR1CjlZ9mtx32LrjRFbrzQjMSuUEAb/n4wOpeQyds\n5FbXOJlp/Le2glh/eiifEVtMhd4oHi21r/BEcl0bxo+fSKPhKz+g+kVSvdOHhf4Y\n3jBWoj37eeCJssKUc/2G0Y5GRPgLazy3NRkQHivfna1oD3JSw1D6YG7JnYcyop2Q\n1jjYonMQ+mMTJAoVQtpYvaNH9Eq70Ho4+xj6Dl2ImlGxiL5sIn+RkAJujchn1Bud\nVunIry+brbt95e+cjuyloSldisjbZafssLdCmevoQDsiyoe/DpKtvoudE0SC/YSa\nKQIDAQAB\n-----END PUBLIC KEY-----\n"
    }
  ],
  "assertionMethod": [
    "did:tangle:5iAEsDp78nquj69oGeV8R9zV5YTkytQogwJC7fW8YQYSqxgz3Fha5zMbELujvh6gWoLR8U2UD#keys-1"
  ]
}
```

#### Example

```bash
$ curl -X GET \
  https://demokits.biilabs.io/api/did/did:tangle:5iAEsDp78nquj69oGeV8R9zV5YTkytQogwJC7fW8YQYSqxgz3Fha5zMbELujvh6gWoLR8U2UD
```
