# motomarks-js

This repository’s client was written against an earlier Motomarks API contract. For a new integration, use the current guides below instead of copying the examples from this client.

- [React](https://motomarks.io/integrations/react) and [Next.js](https://motomarks.io/integrations/nextjs): add car brand logos to an app.
- [Image CDN](https://motomarks.io/docs/image-cdn): build logo URLs with a publishable key.
- [JSON API](https://motomarks.io/docs/api-reference): retrieve brand metadata from your backend.
- [Postman collection](https://motomarks.io/motomarks.postman_collection.json): try requests with your own keys.

## Keep API keys separate

Use a publishable key (`pk_`) for logo URLs that a browser can see. Keep secret keys (`sk_`) on your backend for the JSON API. Do not use a secret key with this client. Its generated logo URLs include the credential you configure. If you have exposed a secret in a browser or other public location, revoke it and issue a replacement. See [API keys](https://motomarks.io/docs/platform/api-keys).

## License

MIT © [Motomarks](https://motomarks.io)
