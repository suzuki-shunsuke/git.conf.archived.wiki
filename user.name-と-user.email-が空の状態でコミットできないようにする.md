huskyを使う

package.json

```
"precommit": "bin/_test-username-email"
```

```bash
#!/bin/bash

set -e

git config user.name > /dev/null || (echo "ERROR: git's user.name is empty!" && exit 1)
git config user.email > /dev/null || (echo "ERROR: git's user.email is empty!" && exit 1)
```