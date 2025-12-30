# Signatures

After finalizing SPEC.md for a release (e.g., v1.0.0):

1) Generate SHA256:
   sha256sum SPEC.md > signatures/KAWI-GENESIS-v1.0.0.sha256

2) (Optional) Create a PGP detached signature:
   gpg --armor --detach-sign SPEC.md

Commit the signature files, then tag and release.
