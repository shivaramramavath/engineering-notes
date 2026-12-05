# i18n and Formatting Patterns

- Store **UTC ISO-8601** timestamps and **integer minor currency units** (`cents`) in API payloads; format dates, numbers, and currencies in the user's locale/timezone at the UI boundary only.
- Use ICU MessageFormat for plurals/gender rather than string concatenation.
