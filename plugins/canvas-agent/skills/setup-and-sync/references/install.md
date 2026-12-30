# Install and update Canvas Agent

Use Node.js 22 or newer and npm. The CLI is distributed as a versioned GitHub
Release tarball from `davidjoshlee/canvas-agent`. The package is private to npm;
do not run `npx canvas-agent` or install the unscoped name from the npm registry.

## macOS and Linux

Run this in a terminal with a writable npm global prefix. The commands download
the release into a temporary directory, verify the checksum, and install the
verified tarball globally. Stop if any command fails.

```sh
(
  set -eu
  node -e 'if (+process.versions.node.split(".")[0] < 22) { console.error("Node.js 22+ required"); process.exit(1) }'
  dir=$(mktemp -d)
  trap 'rm -rf "$dir"' EXIT
  base=https://github.com/davidjoshlee/canvas-agent/releases/download/v0.4.0
  curl -fL --retry 3 "$base/canvas-agent-0.4.0.tgz" -o "$dir/canvas-agent-0.4.0.tgz"
  curl -fL --retry 3 "$base/SHA256SUMS" -o "$dir/SHA256SUMS"
  cd "$dir"
  node -e '
    const fs = require("node:fs"), crypto = require("node:crypto");
    const file = "canvas-agent-0.4.0.tgz";
    const line = fs.readFileSync("SHA256SUMS", "utf8").trim();
    const entry = /^([a-fA-F0-9]{64}) [ *](.+)$/.exec(line);
    const digest = crypto.createHash("sha256").update(fs.readFileSync(file)).digest("hex");
    if (!entry || entry[2] !== file || entry[1].toLowerCase() !== digest)
      throw new Error("Invalid checksum or checksum mismatch");
  '
  npm install --global --ignore-scripts --no-audit --no-fund ./canvas-agent-0.4.0.tgz
  canvas-agent --version
  canvas-agent --help
  canvas-agent instructions --json
)
```

The checksum verifies the download against the release's checksum file. Trust
the repository and release publisher before installing. npm may download locked
dependencies from the npm registry. If global installation reports a permissions
error, use a user-owned Node installation or npm global prefix and ensure its
`bin` directory is on PATH. Do not use sudo to work around the error.

## Windows

Use Node.js 22+ and npm in PowerShell. Run in a terminal with a writable npm
global prefix. Stop if a command fails.

```powershell
& {
  $ErrorActionPreference = "Stop"
  node -e 'if (+process.versions.node.split(".")[0] < 22) process.exit(1)'
  if ($LASTEXITCODE -ne 0) { throw "Node.js 22+ required" }
  $dir = Join-Path ([System.IO.Path]::GetTempPath()) ([System.Guid]::NewGuid().ToString())
  New-Item -ItemType Directory -Path $dir | Out-Null
  try {
    $base = "https://github.com/davidjoshlee/canvas-agent/releases/download/v0.4.0"
    $archive = Join-Path $dir "canvas-agent-0.4.0.tgz"
    $sums = Join-Path $dir "SHA256SUMS"
    Invoke-WebRequest -Uri "$base/canvas-agent-0.4.0.tgz" -OutFile $archive
    Invoke-WebRequest -Uri "$base/SHA256SUMS" -OutFile $sums
    $line = (Get-Content $sums -Raw).Trim()
    if ($line -notmatch '^([a-fA-F0-9]{64})\s+\*?canvas-agent-0\.4\.0\.tgz$') {
      throw "Invalid checksum file"
    }
    $expected = $Matches[1]
    if ((Get-FileHash $archive -Algorithm SHA256).Hash -ne $expected) {
      throw "Checksum mismatch"
    }
    npm install --global --ignore-scripts --no-audit --no-fund $archive
    if ($LASTEXITCODE -ne 0) { throw "npm installation failed" }
  } finally {
    Remove-Item -Recurse -Force $dir
  }
}
canvas-agent --version
canvas-agent --help
canvas-agent instructions --json
```

## Use the installed instructions

Read the paths returned by `canvas-agent instructions --json` and use the
installed skill's relative references. Restart the coding host if it has not
discovered newly installed skills. Select an explicit private config path and
vault path during setup. Keep the token in the configured environment variable
or private adjacent `.env` outside the vault. Never request or print it.

For an update, repeat the download and verification with the desired published
version and matching filename, then install that tarball globally. Check the
version and instruction paths again. Existing configs and vaults remain in place.
A source checkout can instead run `npm ci`, `npm run build`, and
`node /absolute/checkout/dist/cli.js`. Always use the explicitly selected
`--config PATH` for workspace commands.
