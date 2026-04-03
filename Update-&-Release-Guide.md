Steps:
1. Build a zip from the package folder called "atomic.zip".
2. Go to the Code section to draft a new release.
3. Create a new tag (tag ment) with the name of the version.
4. Add a title with the format "Atomic X.X.X".
5. Add release notes.
6. Upload the "atomic.zip" and submit.


***

## How the Update System Works

Atomic uses Joomla's built-in update system. Two XML files in the `docs/` folder are served via GitHub Pages at `https://kontent.github.io/Atomic/`:

| Channel | URL | File |
|---|---|---|
| Stable (GA) | `https://kontent.github.io/Atomic/update.xml` | `docs/update.xml` |
| Beta | `https://kontent.github.io/Atomic/update-beta.xml` | `docs/update-beta.xml` |

When a Joomla site checks for updates, it reads the XML file registered in its Extension Manager and compares the `<version>` value against the installed version.

## Releasing a Stable (GA) Update

### 1. Bump version numbers

Update the `<version>` tag in all three XML manifests:

- `tpl_atomic/templateDetails.xml`
- `plg_sampledata_atomic/atomic.xml`
- `pkg_atomic/pkg_atomic.xml`

### 2. Build the ZIP files

```bash
bash build_package.sh
```

This produces three files in the `ZIP/` folder:

- `tpl_atomic_VERSION.zip` — standalone template
- `plg_sampledata_atomic_VERSION.zip` — standalone sample data plugin
- `pkg_atomic_VERSION.zip` — combined package (installs both)

A hash is created in the Terminal. Add this hash to the `<sha256>` in one or both of the XML update files (in /docs):

- `update-beta.xml`
- `update.xml`

### 3. Update the stable update XML

Edit `docs/update.xml`:

- Set `<version>` to the new version number
- Update the `<downloadurl>` tag to point to the new GitHub Release:

```xml
<version>X.Y.Z</version>
<downloadurl type="full" format="zip">https://github.com/Kontent/Atomic/releases/download/vX.Y.Z/atomic.zip</downloadurl>
```

### 4. Create a GitHub Release

1. Go to [Kontent/Atomic Releases](https://github.com/Kontent/Atomic/releases)
2. Click **Draft a new release**
3. Tag: `vX.Y.Z` (e.g. `v5.2.0`)
4. Title: `Atomic vX.Y.Z`
5. Describe the changes in the release notes
6. Attach `pkg_atomic_VERSION.zip` renamed to `atomic.zip` (this is the file Joomla downloads)
7. Publish the release

### 5. Push changes

Commit and push `docs/update.xml` and the updated XML manifests. GitHub Pages will serve the new update XML automatically.

## Releasing a Beta Update

Follow the same steps as a stable release, but:

- Edit `docs/update-beta.xml` instead of `docs/update.xml`
- Use a beta version number (e.g. `5.2.0-beta1`)
- Mark the GitHub Release as a **pre-release**

You can update beta independently of stable. Users on the beta channel will see beta updates; users on the stable channel will only see GA releases.

## How Users Switch Channels

### Via template setting

Atomic includes a **Receive beta updates** toggle in the Joomla Settings tab. When enabled, the `install.php` script switches the registered update site URL from `update.xml` to `update-beta.xml`.

### Manually

Users can also change the URL directly:

1. Go to **System > Update Sites** in the Joomla admin
2. Find **Atomic Update Site**
3. Change the URL:
   - Stable: `https://kontent.github.io/Atomic/update.xml`
   - Beta: `https://kontent.github.io/Atomic/update-beta.xml`

## Testing the Updater

### Quick test (recommended)

1. Install Atomic on a test Joomla site
2. Go to **System > Update Sites** and verify the Atomic entry exists with the correct URL
3. Go to **System > Joomla Update > Extensions Update** (or click "Find Updates")
4. If a newer version is listed in the update XML than what's installed, it will appear as available

### Test with a temporary version bump

1. Temporarily set a higher version in `docs/update.xml` (e.g. `99.0.0`)
2. Push to GitHub and wait for Pages to deploy (~1 minute)
3. Check for updates in Joomla — the update should appear
4. Revert the version number after testing

### Verify the download URL

```bash
curl -sI "https://github.com/Kontent/Atomic/releases/download/vX.Y.Z/atomic.zip" | head -5
```

You should see a `302` redirect (GitHub serves release assets via redirect). A `404` means the release or file doesn't exist.

## File Reference

| File | Purpose |
|---|---|
| `tpl_atomic/templateDetails.xml` | Template manifest — contains version, positions, settings |
| `plg_sampledata_atomic/atomic.xml` | Plugin manifest — contains plugin version |
| `pkg_atomic/pkg_atomic.xml` | Package manifest — contains package version |
| `docs/update.xml` | Stable update channel XML |
| `docs/update-beta.xml` | Beta update channel XML |
| `build_package.sh` | Build script — produces all ZIP files |
