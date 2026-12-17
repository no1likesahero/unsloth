pip-audit -r requirements.txt          # confirm what's actually vulnerable
pip install -U <pkg>                   # bump to patched version
pip freeze | grep -i <pkg>             # pin the fix in your lock/requirements
npm audit                              # list
npm audit fix                          # semver-safe bumps only
npm audit fix --force                  # ⚠️ breaking — check changelog first
"overrides": { "vulnerable-pkg": "^2.0.0" }
