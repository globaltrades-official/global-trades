# Workspace Rules for Global Trades

## Production Deployments (Hostinger & Vercel)
- Whenever any feature, bug fix, or UI change is completed and verified with `npm run build`, **immediately** stage, commit with a concise conventional commit message, and push to `origin main`.
- Pushing to `origin main` automatically updates:
  1. Primary Live Domain: [https://globaltrades.store](https://globaltrades.store) (Hostinger)
  2. Backup Vercel Mirror: [https://globaltrades-calicut.vercel.app](https://globaltrades-calicut.vercel.app)
- Never leave completed changes uncommitted or unpushed; always ensure production is updated immediately.

