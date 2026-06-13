# Cybersecurity Study Notes

Personal notes and write-ups for PortSwigger Web Security Academy labs.

This repository is organized to help each lab write-up capture:

- the vulnerability found
- how the vulnerability works
- evidence and screenshots
- payloads or commands used
- exploitation steps
- remediation guidance
- lessons learned

> Keep notes educational, reproducible, and safe. Avoid publishing credentials, private targets, session cookies, or anything that belongs to a real third-party system.

## Repository Map

```text
cybersecurity-study-notes/
├── labs/
│   └── portswigger/
│       ├── access-control/
│       ├── authentication/
│       ├── business-logic-vulnerabilities/
│       ├── clickjacking/
│       ├── cors/
│       ├── csrf/
│       ├── deserialization/
│       ├── file-upload-vulnerabilities/
│       ├── information-disclosure/
│       ├── jwt/
│       ├── oauth/
│       ├── path-traversal/
│       ├── race-conditions/
│       ├── request-smuggling/
│       ├── sql-injection/
│       ├── ssrf/
│       ├── web-cache-poisoning/
│       ├── web-llm-attacks/
│       ├── websocket-vulnerabilities/
│       ├── xss/
│       └── xxe/
├── payloads/
├── references/
├── templates/
└── tools/
```

## Suggested Lab Workflow

1. Copy `templates/lab-writeup-template.md`.
2. Place it in the matching vulnerability directory under `labs/portswigger/`.
3. Rename it using a readable slug, for example:

   ```text
   labs/portswigger/sql-injection/lab-01-sql-injection-login-bypass.md
   ```

4. Add screenshots under the matching `screenshots/` folder.
5. Add any useful payloads under `payloads/`.
6. Update the category `README.md` and `labs/portswigger/index.md`.

## Naming Conventions

- Use lowercase filenames.
- Use hyphens instead of spaces.
- Prefix lab write-ups with a number when order matters.
- Store screenshots near the lab category, not in the root directory.
- Do not commit secrets, tokens, cookies, or private request data.

## Example Lab Entry

See:

- `labs/portswigger/sql-injection/example-lab-writeup.md`
- `templates/lab-writeup-template.md`

