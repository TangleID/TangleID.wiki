### Resolve Identity from Tangle

Resolve the identity from Tangle.

```
GET /api/did/:did
```

#### Sample Response

```json
{
  "@context": "https://w3id.org/did/v1",
  "id": "did:tangleid:5iJBRLHzr7BoKqUBcA9kbRGSPQ8ygTKTvArkoXyHRFfzoYy5V9GyPu6aLxd9LazPLhS3kmeXv",
  "publicKey": [
    {
      "id": "did:tangleid:5iJBRLHzr7BoKqUBcA9kbRGSPQ8ygTKTvArkoXyHRFfzoYy5V9GyPu6aLxd9LazPLhS3kmeXv#keys-1",
      "type": "RsaVerificationKey2018",
      "controller": "did:tangleid:5iJBRLHzr7BoKqUBcA9kbRGSPQ8ygTKTvArkoXyHRFfzoYy5V9GyPu6aLxd9LazPLhS3kmeXv",
      "publicKeyPem": "-----BEGIN PUBLIC KEY-----\nMIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQC6TYAiJ87nyRyzfW9y1F9hRA9O\nZFQzHEj77CFzKkJ2FwbY7yCs4ErzbC5vTULOO5nfxr4c9csPee/OiM71NFrdxYu6\nOaqQE5+nl2hbatkqCX/D3lt3EjjGtwBZXQs5oo4pU5EbGIA6+GOjxQtmbheW7GJP\n76VGR8pYEmNWqzT5WwIDAQAB\n-----END PUBLIC KEY-----\n"
    }
  ]
}
```

#### Example

```bash
$ curl -X GET \
  https://demokits.biilabs.io/api/did/did:tangleid:Miq5tMGiQ9KPiZYxkmeaFCggpATWriRQBonX32jkSpb8AX3PB3TuRPn9mNHuQjtcVtXcTkmb6M \
  -H 'cache-control: no-cache'
```
