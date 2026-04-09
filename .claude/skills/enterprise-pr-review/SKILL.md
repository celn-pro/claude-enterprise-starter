---
name: enterprise-pr-review
description: Runs full enterprise code review: security, performance, maintainability, compliance
invokable_by: both
---

# Enterprise PR Review Protocol

1. Security checklist (OWASP Top 10, secret scanning, auth)
2. Performance & scalability
3. Test coverage + edge cases
4. Architecture alignment
5. Documentation & changelog
6. One-sentence "Ship / Fix / Discuss" verdict

Always output in this exact format:
✅ Passed / ⚠️ Needs fix / ❌ Block
Detailed findings...
Suggested patch (if needed)
