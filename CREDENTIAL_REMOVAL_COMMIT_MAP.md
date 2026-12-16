# Credential removal from history (16 Dec 2026)

Per reviewer approval to make the repositories temporarily public: the C4 developer's hard-coded DB password in `Backup-BoutiquePOS.ps1` / `Restore-BoutiquePOS.ps1` was replaced with `REMOVED-CREDENTIAL` in **all history** of both repositories (git filter-repo --replace-text). No other content changed: Code `main` tree is identical before/after; only the baseline and slice-1 commits differ, in those 2 lines. Review: only `w0/repomix/W0_C4_scoped_code_repomix.xml` (2 lines), so its originally recorded SHA-256 no longer matches. Repositories were re-created so no old commit remains reachable. Commit IDs changed:

## Code repository (old -> new)
```
480b148 -> 8294493  Merge pull request #4 from sreek4nth/w1/slice-3-settings
e19492d -> a6cd04a  W1 slice 3: versioned settings with inheritance (NR-22)
e32f125 -> 1075bfa  Merge pull request #3 from sreek4nth/w1/slice-2b-shop-grants
6b73075 -> ede7d76  W1 slice 2b: per-shop access grants (NR-02)
4a97b9e -> b4510d6  Merge pull request #2 from sreek4nth/w1/slice-2a-org-scope
1c21b43 -> a1c4cd2  W1 slice 2a: organisation scope (legal entity, shop, godown, counter)
7178e3e -> 56aeed5  Remove hard-coded database password from backup/restore scripts
4d922a6 -> fd640a6  Merge pull request #1 from sreek4nth/w1/slice-1-cloud-readiness
9fd6c36 -> f8085c4  W1 slice 1: fix CI check for unpublished database port
b51c71c -> 07fc592  W1 slice 1: cloud readiness A1-A4 and B1-B4
dc3319e -> d134166  Import accepted C4 baseline unchanged
```

## Review repository (old -> new)
```
08d8709 -> b2f12ae
2a42f0d -> 2a8f1fc
5fb9463 -> c9ce51c
657c65a -> 58966a3
6adcbdb -> 106de26
7f5f728 -> 64b2c2f
8250051 -> 6c0b3a9
a864299 -> 4a862ef
b73b404 -> 6b05285
b9b7ef2 -> dc83553
ca22d0a -> 4310cb1
d1bf3c0 -> e224361
e5ab9b1 -> 26536ce
```

Evidence that cites old IDs (e.g. tested commit 9fd6c36, CI run 49576653457) refers to the same content under the new IDs above. The old CI runs and PR pages were removed with the old repository; CI re-runs on the new `main`.
