# macbuild source backup

This archival branch preserves the source working tree, including local changes and non-Finder ignored files. It also preserves original local commit histories as parents of the snapshot commit. This is an archival merge, not a product integration. No original branch was changed.

`manifest.json` records original refs, reflog commit IDs, every original Git object ID/type, and SHA-256 hashes and Git modes for working files. The only working files omitted are `.DS_Store` Finder metadata. Ignored Solidity artifacts/cache were included.

To restore the working tree, clone this branch and use the project files outside `.macbuild-backup`. Original histories are reachable from this branch; recreate the desired branch at the object ID recorded in the manifest. The original staged/unstaged distinction is recorded in the source status but the archived tree contains the final working-file contents.

Raw recoverable objects and annotated tags are under `git-objects`. Restore one to a Git object database with `git hash-object -w -t TYPE PATH` and verify the returned ID against the filename. These include discarded draft objects that normal branch pushes can omit.

Review archived configuration before running software. This backup does not include macOS extended attributes or local Git configuration containing credentials.
