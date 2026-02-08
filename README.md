# Homebrew Tap for Vaultic

This is the official Homebrew tap for [Vaultic](https://github.com/punitmishra/vaultic), a local-first, hardware-secured password manager with AI-powered management.

## Installation

```bash
brew tap punitmishra/vaultic
brew install vaultic
```

## Usage

```bash
# Initialize vault
vaultic init -n "My Vault"

# Unlock vault
vaultic unlock

# Add entry
vaultic add "GitHub" -u "user@example.com"

# List entries
vaultic list

# Generate password
vaultic generate --length 24

# Lock vault
vaultic lock
```

## Features

- **Multi-method unlock**: Password, BIP39 recovery keys, or hardware keys
- **End-to-end encryption**: XChaCha20-Poly1305 + Argon2id
- **AI-powered**: Ollama integration for password analysis and auto-tagging
- **Secure sharing**: X25519 key exchange with perfect forward secrecy
- **Shell integration**: exec, shell-init for bash/zsh/fish
- **Git credential helper**: Works with `git config credential.helper vaultic`

## Links

- [GitHub Repository](https://github.com/punitmishra/vaultic)
- [Releases](https://github.com/punitmishra/vaultic/releases)
- [Documentation](https://github.com/punitmishra/vaultic#readme)
