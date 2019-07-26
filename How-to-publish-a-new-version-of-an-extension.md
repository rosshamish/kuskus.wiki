Until there's CI/CD releases off pull request merges, it's manual:

1. Bump the version in package.json
2. Add a section to CHANGELOG.md
3. `git commit -m 'name-of-extension vX.Y.Z'`
4. `vsce publish`

