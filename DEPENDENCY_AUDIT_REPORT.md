# Dependency Audit Report - Spacetagram

**Date:** 2025-12-16
**Audited by:** Claude

## Executive Summary

The project has **21 security vulnerabilities** (2 critical, 9 high, 6 moderate, 4 low) affecting all dependencies. All packages are significantly outdated, with versions ranging from 3-4 years old. Immediate action is required to address critical vulnerabilities in axios and ejs.

---

## 🚨 Critical Security Vulnerabilities

### 1. **axios** (v0.24.0 → v1.13.2)
**Severity:** HIGH/CRITICAL
**Issues:**
- Cross-Site Request Forgery (CSRF) vulnerability
- Denial of Service (DoS) through lack of data size check
- SSRF and credential leakage via absolute URL

**Impact:** Could allow attackers to forge requests, cause service disruption, or leak sensitive credentials.
**Recommendation:** Update to v1.13.2 (breaking changes expected)

### 2. **ejs** (v3.1.6 → v3.1.10)
**Severity:** CRITICAL
**Issues:**
- Template injection vulnerability (GHSA-phwq-j96m-2c2q)
- Lacks certain pollution protection (GHSA-ghr5-ch3p-vcr6)

**Impact:** Could allow arbitrary code execution through template injection.
**Recommendation:** Update to v3.1.10 immediately (patch update, minimal breaking changes)

### 3. **express** (v4.17.2 → v4.22.1)
**Severity:** HIGH
**Issues:**
- Multiple vulnerabilities through dependencies (body-parser, cookie, path-to-regexp, qs, send, serve-static)
- body-parser vulnerable to DoS when URL encoding is enabled
- cookie accepts out-of-bounds characters
- path-to-regexp contains ReDoS vulnerabilities

**Impact:** Various attack vectors including DoS and injection attacks.
**Recommendation:** Update to v4.22.1 (stay on v4.x for stability)

---

## 📦 Outdated Packages

| Package | Current | Latest Stable | Version Gap | Update Type |
|---------|---------|---------------|-------------|-------------|
| axios | 0.24.0 | 1.13.2 | 3+ years | Major |
| dotenv | 10.0.0 | 17.2.3 | 3+ years | Major |
| ejs | 3.1.6 | 3.1.10 | Minor | Patch |
| express | 4.17.2 | 4.22.1 (stable v4) | Minor | Patch |
| express | 4.17.2 | 5.2.1 (latest) | Major | Major |
| nodemon | 2.0.15 | 3.1.11 | 3+ years | Major |

---

## 🧹 Unnecessary Bloat & Configuration Issues

### 1. **nodemon** - Miscategorized Dependency
**Issue:** Listed as production dependency instead of devDependency
**Impact:** Increases production bundle size unnecessarily
**Recommendation:** Move to devDependencies

```json
"dependencies": {
  // Remove nodemon from here
},
"devDependencies": {
  "nodemon": "^3.1.11"  // Add here instead
}
```

### 2. **Missing Start Scripts**
**Issue:** No proper start script for production
**Current:** Only has `"test": "echo \"Error: no test specified\" && exit 1"`
**Recommendation:** Add proper scripts:

```json
"scripts": {
  "start": "node app.js",
  "dev": "nodemon app.js",
  "test": "echo \"Error: no test specified\" && exit 1"
}
```

---

## 📊 Transitive Dependency Vulnerabilities

The following vulnerabilities exist in nested dependencies:

- **follow-redirects** (via axios): Exposure of sensitive information
- **minimist**: Prototype pollution (CRITICAL)
- **semver**: Regular expression DoS
- **http-cache-semantics**: ReDoS vulnerability
- **got** (via nodemon → update-notifier): Redirect to UNIX socket
- **brace-expansion**: ReDoS vulnerability
- **braces**: Uncontrolled resource consumption
- **minimatch**: ReDoS vulnerability

Most will be resolved by updating parent packages.

---

## ✅ Recommended Actions (Priority Order)

### Immediate (Do Now)
1. **Update ejs** to 3.1.10 (CRITICAL vulnerability fix, simple patch update)
2. **Update axios** to 1.13.2 (multiple security fixes, test thoroughly for breaking changes)
3. **Update express** to 4.22.1 (security fixes, staying on v4.x for stability)

### High Priority (This Week)
4. **Move nodemon** to devDependencies
5. **Update dotenv** to 17.2.3 (major version jump, check changelog)
6. **Update nodemon** to 3.1.11 (development tool, low risk)
7. **Add proper npm scripts** for start/dev

### Testing Required
8. After updates, thoroughly test:
   - NASA API integration (axios changes)
   - Template rendering (ejs changes)
   - Route handling (express changes)
   - Environment variable loading (dotenv changes)

---

## 🔧 Recommended Updated package.json

```json
{
  "name": "spacetagram",
  "version": "1.0.0",
  "description": "Web app built for the shopify front-end internship application. Recieves images from NASA's picture of the day api and shows them to users. Users can like/unlike images.",
  "main": "app.js",
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/swapnil233/Spacetagram.git"
  },
  "keywords": [
    "shopify",
    "html",
    "css",
    "node",
    "express",
    "NASA",
    "API",
    "front-end"
  ],
  "author": "MD Hasan Sahria Iqbal",
  "license": "MIT",
  "bugs": {
    "url": "https://github.com/swapnil233/Spacetagram/issues"
  },
  "homepage": "https://github.com/swapnil233/Spacetagram#readme",
  "dependencies": {
    "axios": "^1.13.2",
    "dotenv": "^17.2.3",
    "ejs": "^3.1.10",
    "express": "^4.22.1"
  },
  "devDependencies": {
    "nodemon": "^3.1.11"
  }
}
```

---

## 🛡️ Security Best Practices for Future

1. **Regular audits**: Run `npm audit` weekly or before deployments
2. **Automated updates**: Consider using Dependabot or Renovate for automated PR updates
3. **Lock file**: Ensure package-lock.json is committed to version control
4. **Update strategy**: Set a quarterly schedule for dependency updates
5. **Testing**: Always test after updates, especially for major version bumps

---

## 📈 Migration Risks

### Low Risk (Safe to update)
- ejs: 3.1.6 → 3.1.10 (patch)
- express: 4.17.2 → 4.22.1 (minor)
- nodemon: Position change only

### Medium Risk (Review changelogs)
- dotenv: 10.0.0 → 17.2.3 (API may have changed)
- nodemon: 2.0.15 → 3.1.11 (major version, dev only)

### High Risk (Requires testing)
- axios: 0.24.0 → 1.13.2 (major version, API changes likely)
  - Check for breaking changes in request/response interceptors
  - Verify error handling still works
  - Test all API calls thoroughly

---

## 🎯 Success Metrics

After implementing recommendations:
- ✅ 0 critical vulnerabilities (down from 2)
- ✅ 0 high vulnerabilities (down from 9)
- ✅ All packages within 1 major version of latest
- ✅ Proper dev/prod dependency separation
- ✅ Updated within last 6 months

---

## Additional Notes

- All current dependencies ARE being used in the codebase (verified)
- No unnecessary packages detected beyond the nodemon categorization issue
- Consider adding a `.npmrc` file with `save-exact=true` for better version control
- Consider adding a `.nvmrc` file to specify Node.js version

---

**Report End**
