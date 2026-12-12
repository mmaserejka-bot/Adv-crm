name: Build Advokat CRM Windows Installer

on:
  workflow_dispatch:
  push:
    paths:
      - '**.zip'
      - '.github/workflows/build.yml'

jobs:
  build:
    runs-on: windows-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20

      - name: Find and extract CRM archive
        shell: pwsh
        run: |
          $zip = Get-ChildItem -Path . -Filter *.zip -Recurse |
            Where-Object { $_.FullName -notmatch '\\.git\\' } |
            Select-Object -First 1

          if (!$zip) {
            throw "CRM ZIP archive not found in repository"
          }

          Write-Host "Found archive: $($zip.FullName)"

          $dest = "$env:RUNNER_TEMP\crm-source"

          New-Item -ItemType Directory -Force -Path $dest

          Expand-Archive -Path $zip.FullName -DestinationPath $dest -Force

          $pkg = Get-ChildItem -Path $dest -Filter package.json -Recurse |
            Where-Object { $_.FullName -notmatch 'node_modules' } |
            Select-Object -First 1

          if (!$pkg) {
            Get-ChildItem $dest -Recurse -File |
              Select-Object -First 100 FullName
            throw "package.json not found inside CRM archive"
          }

          $dir = $pkg.Directory.FullName

          Write-Host "CRM project found: $dir"

          "APP_DIR=$dir" >> $env:GITHUB_ENV

      - name: Install dependencies
        shell: pwsh
        run: |
          Set-Location $env:APP_DIR

          if (Test-Path package-lock.json) {
            npm ci
          } else {
            npm install
          }

      - name: Build Windows installer
        shell: pwsh
        run: |
          Set-Location $env:APP_DIR
          npx electron-builder --win nsis portable

      - name: Upload installer
        uses: actions/upload-artifact@v4
        with:
          name: Advokat-CRM-Premium-Windows
          path: |
            ${{ env.APP_DIR }}/dist/*.exe
          if-no-files-found: error
