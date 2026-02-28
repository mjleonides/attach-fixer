# Attach Fixer

When I migrated from Notesnook to Obsidian, there were many attachments exported from Notesnook that did not have a file extension. It seems that Obsidian uses this extension to know if it can handle the file type. With no extension, these files are not usable in Obsidian. This script is designed to fix that issue by detecting the correct file extensions, updating the files, and updating the references in your notes.

### Arguments

- `attach_dir`: The directory containing the attachments to be fixed.
- `ref_dir`: The directory containing the notes that reference the attachments. (It will automatically search subdirectories)

## TODO

1. Traverse given directory
2. Detect file type by content
3. Map MIME type to file extension
4. Rename files with correct extension
5. Find references in notes
6. Update references with new file names

## Additional Requirements

- [x] Log actions to console
- [x] Log changes made to a file
