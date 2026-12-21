## Quick checklist (stable release)

1. Bump `<version>` in `tpl_atomic/templateDetails.xml` and `pkg_atomic/pkg_atomic.xml` (and `plg_sampledata_atomic/atomic.xml` if the plugin changed).
2. In `docs/update.xml` (and `docs/update-beta.xml`), set `<version>` and the `<downloadurl>` for the new release.
3. Run `bash build_package.sh`. It builds the ZIPs and writes the SHA-256 hashes into the feeds.
4. Create a GitHub release: tag `vX.Y` (e.g. `v5.3`), title `Atomic vX.Y`, release notes, and attach `pkg_atomic_X.Y.Z.zip` and `tpl_atomic_X.Y.Z.zip`.
5. Commit and push the manifests and `docs/`. GitHub Pages serves the new feed.
6. Check the download URL and hash, then check for updates on a test site.
7. After updating the test site, check that Atomic's CSS and JS files have version strings (see **Check that updated CSS and JS reach visitors**).

Details for each step are below.

***

## How the Update System Works

Atomic uses Joomla's built-in update system. Two XML feeds in the `docs/` folder are served by GitHub Pages at `https://kontent.github.io/Atomic/`:

| Channel | URL | File |
|---|---|---|
| Stable (GA) | `https://kontent.github.io/Atomic/update.xml` | `docs/update.xml` |
| Beta | `https://kontent.github.io/Atomic/update-beta.xml` | `docs/update-beta.xml` |

Each feed has one `<update>` entry for the template (`<element>atomic</element>`). That entry downloads the **package** ZIP (`pkg_atomic_X.Y.Z.zip`), which installs both the template and the sample data plugin.

When a Joomla site checks for updates, it reads the feed registered for Atomic and compares that entry's `<version>` with the installed version. When the site installs the update, Joomla checks the downloaded file against the entry's `<sha256>`. If they don't match, the update fails, so the hash must always be the hash of the file the `<downloadurl>` points to.

## Releasing a Stable (GA) Update

### 1. Bump version numbers

Set the new version in `<version>` in:

- `tpl_atomic/templateDetails.xml` (template)
- `pkg_atomic/pkg_atomic.xml` (package)

These two always share a version number. The sample data plugin (`plg_sampledata_atomic/atomic.xml`) has its own version number; bump it only when the plugin itself changed.

### 2. Update the feeds

Edit the `<update>` entry in `docs/update.xml`:

```xml
<version>X.Y.Z</version>
<downloadurl type="full" format="zip">https://github.com/Kontent/Atomic/releases/download/vX.Y/pkg_atomic_X.Y.Z.zip</downloadurl>
```

- The tag in the URL must match the release tag you'll create in step 4 (see the tag format there).
- Leave `<sha256>` alone; the build script fills it in.
- Leave `<tag>` as `stable`.

Beta users should get stable releases too, so make the same change in `docs/update-beta.xml` unless the beta channel is currently ahead with a newer beta.

### 3. Build the ZIP files

```bash
bash build_package.sh
```

This creates three files in the `ZIP/` folder (which isn't committed):

- `pkg_atomic_X.Y.Z.zip`: the package (template + plugin). This is the file Joomla downloads.
- `tpl_atomic_X.Y.Z.zip`: the template on its own
- `plg_sampledata_atomic_V.V.V.zip`: the plugin on its own, named with the plugin's version

The script also writes the SHA-256 hash into every feed entry whose `<version>` matches the version being built. It uses the hash of whichever ZIP that entry's `<downloadurl>` names. Entries for other versions are left alone, and the script prints which feeds it updated. That's why the feeds are edited **before** building.

Build once per release. Rebuilding produces a ZIP with a different hash, so if you rebuild, upload the new ZIPs too.

### 4. Create a GitHub Release

1. Go to [Kontent/Atomic Releases](https://github.com/Kontent/Atomic/releases) and click **Draft a new release**.
2. **Tag:** `v` plus the version, without a trailing `.0` (5.3.0 → `v5.3`, 5.3.1 → `v5.3.1`). It must match the tag in the feed's `<downloadurl>`.
3. **Title:** `Atomic vX.Y` (e.g. `Atomic v5.3`)
4. Write release notes describing the changes.
5. Attach `pkg_atomic_X.Y.Z.zip` and `tpl_atomic_X.Y.Z.zip` from the `ZIP/` folder.
6. Publish the release.

If you use the GitHub CLI, this does the same thing:

```bash
gh release create vX.Y ZIP/pkg_atomic_X.Y.Z.zip ZIP/tpl_atomic_X.Y.Z.zip --title "Atomic vX.Y" --notes-file NOTES.md
```

### 5. Push changes

Commit and push the updated manifests, `docs/update.xml` and `docs/update-beta.xml` (if changed), and any other release changes. GitHub Pages publishes the feeds within a minute or two.

Publish the release (step 4) before pushing the feeds; otherwise sites that check for updates in between see a download URL that doesn't exist yet.

### 6. Verify

Check that the download URL works:

```bash
curl -sI "https://github.com/Kontent/Atomic/releases/download/vX.Y/pkg_atomic_X.Y.Z.zip" | head -1
```

You should see a `302` redirect (GitHub serves release assets through a redirect). A `404` means the tag or file name doesn't match.

Check that the live feed's hash matches the uploaded file:

```bash
curl -s https://kontent.github.io/Atomic/update.xml | grep -o '<sha256>[^<]*'
curl -sL "https://github.com/Kontent/Atomic/releases/download/vX.Y/pkg_atomic_X.Y.Z.zip" | shasum -a 256
```

The two values must be the same. Then check for updates on a test site (see **Testing the Updater** below).

## Releasing a Beta Update

Follow the same steps as a stable release, with these differences:

- Edit only `docs/update-beta.xml`; leave `docs/update.xml` on the current stable release.
- Use a beta version number (e.g. `5.4.0-beta1`) in the manifests and the beta feed.
- Change the beta entry's `<tag>` to `beta`.
- Mark the GitHub release as a **pre-release**.

Because the build script only updates entries matching the version being built, the stable feed keeps its correct hash.

Joomla only offers `beta`-tagged updates to sites whose **Minimum Stability** (in **System > Global Configuration > Installer**) is set to Beta or lower. Sites left at the default (Stable) won't see beta builds even on the beta channel.

When the final release ships, put it in both feeds with `<tag>stable</tag>` so beta users move on to it.

## How Users Switch Channels

### Via template setting

The **Receive beta updates** toggle is in the template's **Joomla Settings** tab. Atomic points its update site at `update-beta.xml` when it's on and at `update.xml` when it's off. The switch happens when the template settings are saved, and again whenever Atomic is installed or updated.

### Manually

Users can also change the URL directly:

1. Go to **System > Update Sites** in the Joomla admin.
2. Open **Atomic Update Site**.
3. Change the URL:
   - Stable: `https://kontent.github.io/Atomic/update.xml`
   - Beta: `https://kontent.github.io/Atomic/update-beta.xml`

## Testing the Updater

### Quick check

1. Install the previous release of Atomic on a test Joomla site.
2. Go to **System > Update Sites** and check that **Atomic Update Site** exists with the right URL.
3. Go to **System > Update: Extensions** and click **Check for Updates**.
4. The new version should be listed. Install it to confirm the download and hash check succeed.

### Check that updated CSS and JS reach visitors

Browsers and CDNs such as Cloudflare can keep CSS and JS files for weeks. If a file's URL stays the same after an update, visitors keep getting the old copy while the page HTML is new. In 5.4.0, `atomic.min.css` was linked without a version string, so on sites behind a cache the new menu markup was shown with the old stylesheet and the dropdown menus broke. 5.4.1 fixed this.

After updating the test site, list the Atomic files the home page loads:

```bash
curl -s http://localhost/ | grep -oE '(href|src)="[^"]*(media/templates/site/atomic|templates/atomic)/[^"]*\.(css|js)[^"]*"'
```

Each URL must end with a version string, either `?v=` followed by a number or Joomla's media version (such as `?3e212d`). Run it before and after the update: the value must change. Check `index.php?tmpl=component` and an error page (any missing URL) as well, since `component.php` and `error.php` have their own `<head>`.

The only file allowed without a version is `templates/atomic/css/template.css` when the **Cache busting** setting is off, because that file belongs to the site owner.

When you add a stylesheet or script to the template, give it a version string:

- Register it in `joomla.asset.json` or load it with the Web Asset Manager. Joomla adds its media version, which changes whenever an extension is installed or updated.
- If it has to be a hand-written `<link>` or `<script>` tag, append `atomicMediaVersion('css/file.css')` (in `helper.php`) to the URL, as `index.php` does for `atomic.min.css`.

### Testing a feed before publishing it

Don't put test versions (such as `99.0.0`) in the public feeds; every Atomic site checking for updates would see them. Serve the feed from your own machine instead:

1. Make your feed changes and run the build.
2. In the repository, run `python3 -m http.server 8000 --directory docs`.
3. On a local test site, change the Atomic update site URL to `http://localhost:8000/update.xml`.
4. Check for updates on the test site. The new version should appear. Installing it downloads from the `<downloadurl>`, so for a full test either publish the release first or temporarily point `<downloadurl>` at a locally served copy of the ZIP.
5. Set the update site URL back afterwards.

## File Reference

| File | Purpose |
|---|---|
| `tpl_atomic/templateDetails.xml` | Template manifest: version, positions, settings, update server |
| `plg_sampledata_atomic/atomic.xml` | Plugin manifest: plugin version (versioned separately) |
| `pkg_atomic/pkg_atomic.xml` | Package manifest: package version (same as the template), update server |
| `docs/update.xml` | Stable update feed |
| `docs/update-beta.xml` | Beta update feed |
| `build_package.sh` | Builds the three ZIPs and writes the hashes into the feeds |
