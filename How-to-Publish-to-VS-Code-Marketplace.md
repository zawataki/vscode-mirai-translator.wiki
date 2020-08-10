
1. Update files.
   1. Update `version` in [package.json](../blob/master/package.json).
   1. Add the updated version info to [CHANGELOG.md](../blob/master/CHANGELOG.md).

1. Commit the changes.

1. Push the commit.
   ```bash
   git push && git push --tags
   ```

1. Wait for the automated publish by [Azure Pipelines](https://dev.azure.com/zawa640567/VS%20Code/_build?definitionId=1&_a=summary).

1. Done 👍 