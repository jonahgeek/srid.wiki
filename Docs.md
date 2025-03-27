# SRID 1.0.0

Welcome to the official documentation for **SRID** (Shared Root Identifier) – a TypeScript library for generating consistent, traceable, and linked identifiers across users, wallets, and transactions.

---

## 📌 Overview
SRID allows you to generate IDs based on country, date, and a unique hash chunk. These IDs are internally linked via a common root, enabling simplified tracing and correlation of user-related actions.

---

## 📦 Installation

```bash
npm install srid
```

---

## 🚀 Getting Started

### Importing the Library
```ts
import SRID from 'srid';
```

### Creating an SRID Instance
```ts
const srid = new SRID('KE');
```
> The constructor accepts a **2-letter country code** (e.g., `"KE"`, `"NG"`, `"US"`).

---

## 🔧 API Reference

### `new SRID(countryCode: string)`
Creates a new generator instance with a shared root ID.

### `getSharedId(): string`
Returns the base SRID string in the format: `COUNTRY + YYMMDD + '-' + HASH`

Example: `KE250327-A7K2Z9`

### `generateUserId(): string`
Returns a user ID in the format: `USR-SHARED_ID`

Example: `USR-KE250327-A7K2Z9`

### `generateWalletId(): string`
Returns a wallet ID in the format: `WLT-SHARED_ID`

Example: `WLT-KE250327-A7K2Z9`

### `generateTransactionId(): string`
Returns a transaction ID in the format: `TXN-SHARED_ID-SEQ`

Example:
```ts
srid.generateTransactionId(); // TXN-KE250327-A7K2Z9-001
srid.generateTransactionId(); // TXN-KE250327-A7K2Z9-002
```

---

## 🧪 Testing

Run tests with:
```bash
npm test
```

Test coverage is automatically reported to Codecov if set up via GitHub Actions.

---

## 📁 File Structure (Simplified)

```
/src
  srid.ts           # Core SRID class
  tests/
    index.test.ts   # Jest tests

build/              # Compiled output
README.md           # Project overview
LICENSE             # MIT License
package.json        # Package config
```

---

## 📚 Use Cases

- Remittance and payment platforms
- Fintech and wallet apps
- CRM/customer lifecycle tracking
- Audit-friendly systems

---

## 🛠 Versioning

SRID uses [Semantic Versioning](https://semver.org/): `MAJOR.MINOR.PATCH`

- `PATCH`: Bug fixes, non-breaking
- `MINOR`: New features, backward compatible
- `MAJOR`: Breaking changes

---

## 📖 Additional Resources

- [README.md](./README.md)
- [License](./LICENSE)
- [Versioning Guide](./VERSIONING.md)
- [Tests](./src/tests/index.test.ts)

---

For questions or contributions, visit the [GitHub repository](https://github.com/jonahgeek/srid).

Happy linking! 🔗