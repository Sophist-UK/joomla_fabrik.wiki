By: Sophist

When using a databasejoin with Ajax, it would run the ajax twice because it was watching itself for changes, and after the first ajax call it would change its own value.