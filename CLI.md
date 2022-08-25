查詢 git commit
- git log --pretty=format:"%h %s [%an]" | sed -e "s/'/'/g" | grep 'commit content';
