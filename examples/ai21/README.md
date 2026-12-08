# AI21 Labs: publish each model's facts in its models listing

- Upstream spec: AI21 API documentation https://docs.ai21.com (API references
  for its model families, also served via Amazon Bedrock); SDK
  `AI21Labs/ai21-python`.
- Deliverables: `client/check.ts` (reference client, bun/node) and `server/`
  (a listing item whose `describedby` carries a model-layer facts document in
  the published shape, contract H4; fixture limits are illustrative).
- Integration point (host side): the models listing response — one descriptor
  per item from the route's own facts (H1-H5); client precedence is C4.
- Verification: `bun client/check.ts server/listing.json jamba-1.5-large` prints
  `{"model":"jamba-1.5-large","layer":"model","context":131072,"output":8192}`
  with digest and size verified.
