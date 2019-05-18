# How to release a new version of WalletCpp

## In WalletCpp Repository

1. Adapt `CHANGELOG-vx.md`.
2. Adapt `debian/changelog`.
3. Adapt `CMakeLists.txt`: empty `PROJECT_VERSION_APPENDIX` variable.
4. Run `git srelease x.x.x CHANGELOG-v*.md CMakeLists.txt debian/changelog`; and push, etc.

## In Homebrew Repository

1. Run release script in Homebrew repository.

## Optional

- Adapt [WalletCpp Homepage](https://wallet.fox21.at/).
- Update [Demo page](https://wallet.fox21.at/demo/).
