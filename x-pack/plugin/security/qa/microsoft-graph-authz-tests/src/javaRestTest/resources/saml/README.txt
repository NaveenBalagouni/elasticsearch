#
# Script / Instructions to (re)generate the certificates + keys in this directory
#
# IMPORTANT: The signing.key file is intentionally excluded from version control
# for security reasons. You must generate these files locally before running tests.
#
# You can run this with bash, provided "elasticsearch-certutil" is somewhere on your path (or aliased)

#
# Step 1: Create a Signing Key in PEM format
#
# SECURITY NOTE: Never commit the generated signing.key file to version control.
# Private keys should always be kept separate and generated locally.
#
elasticsearch-certutil cert --self-signed --pem --out ${PWD}/signing.zip -days 9999 -keysize 2048 -name "signing"
unzip signing.zip
mv signing/signing.* ./
rmdir signing
rm signing.zip

# After running these commands, you should have:
# - signing.key (contains the private key - DO NOT COMMIT THIS)
# - signing.crt (contains the certificate - safe to commit)

