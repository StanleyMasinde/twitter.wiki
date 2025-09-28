# Installation

Download the prebuilt binary for your operating system and architecture from the [Releases](../../releases/latest) page.

---

## Linux (x64)

```bash
wget https://github.com/StanleyMasinde/twitter/releases/latest/download/twitter-linux-x64.tar.gz \
  && tar -xzf twitter-linux-x64.tar.gz \
  && rm twitter-linux-x64.tar.gz
sudo mv twitter /usr/local/bin/
sudo chmod +x /usr/local/bin/twitter
````

---

## macOS (Intel)

```bash
curl -L https://github.com/StanleyMasinde/twitter/releases/latest/download/twitter-darwin-x64.tar.gz | tar -xz
sudo mv twitter /usr/local/bin/
sudo chmod +x /usr/local/bin/twitter
```

---

## macOS (Apple Silicon)

```bash
curl -L https://github.com/StanleyMasinde/twitter/releases/latest/download/twitter-darwin-arm64.tar.gz | tar -xz
sudo mv twitter /usr/local/bin/
sudo chmod +x /usr/local/bin/twitter
```

---

## Windows (x64, PowerShell)

```powershell
# Download and extract
Invoke-WebRequest -Uri https://github.com/StanleyMasinde/twitter/releases/latest/download/twitter-windows-x64.zip -OutFile twitter.zip
Expand-Archive -Force twitter.zip -DestinationPath .

# Move exe to a user bin directory
$dest = "$env:USERPROFILE\bin"
New-Item -ItemType Directory -Force -Path $dest | Out-Null
Move-Item -Force ".\twitter.exe" "$dest\twitter.exe"

# Add bin directory to PATH (persistent, per-user)
$old = [Environment]::GetEnvironmentVariable("Path","User")
if ($old -notlike "*$dest*") {
  [Environment]::SetEnvironmentVariable("Path","$old;$dest","User")
}

# Make it available in this session
$env:Path += ";$dest"
```

---

## Verify Installation

Check the CLI is available:

```bash
twitter --help
```

You should see the list of supported commands.