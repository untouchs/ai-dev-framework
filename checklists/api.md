# API Checklist

Use this before accepting API changes.

## Contract

- [ ] Consumers are known.
- [ ] Request and response shapes are documented.
- [ ] Validation rules are explicit.
- [ ] Error responses are consistent.
- [ ] Versioning or compatibility needs are considered.

## Security

- [ ] Authentication requirements are clear.
- [ ] Authorization is enforced on the backend.
- [ ] Sensitive fields are not exposed.
- [ ] Rate or abuse concerns are considered when relevant.

## Verification

- [ ] Success path is tested.
- [ ] Validation failure is tested.
- [ ] Authorization failure is tested.
- [ ] Backward compatibility is checked when needed.

