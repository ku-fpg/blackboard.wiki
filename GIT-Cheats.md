This brings publish uptodate with master changes.

    % git checkout publish
    % git rebase
    % git checkout master

### to remove all local changes

For a specific file use:

    git checkout path/to/file/to/revert

For all unstaged files use:

    git checkout -- .

Make sure to include the period at the end.

