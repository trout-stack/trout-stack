# Publishing your GitHub profile

## 1. Set profile information

Open https://github.com/settings/profile and use the settings in `docs/profile-settings.md`. Upload your preferred avatar PNG from `assets/`.

## 2. Create the special profile repository

The public repository `trout-stack/trout-stack` is the special profile repository. Its root README.md appears on your GitHub profile. See https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-github-profile/customizing-your-profile/managing-your-profile-readme for details.

With GitHub CLI installed, authenticate and check that you are using the intended account:

```bash
gh auth login
gh api user --jq .login
```

If it prints `trout-stack` and the profile repository does not already exist, create and clone it:

```bash
gh repo create trout-stack/trout-stack --public --description 'Personal GitHub profile' --add-readme --clone
cd trout-stack
```

If it already exists, clone it instead:

```bash
gh repo clone trout-stack/trout-stack
cd trout-stack
```

## 3. Publish the README and banner

Extract the kit outside the cloned repository. Copy the kit's README.md and, optionally, `assets/banner-mountains.png` into the corresponding locations in the clone. Change the example path to your actual extraction directory:

```bash
KIT="$HOME/Downloads/trout-stack"
cp "$KIT/README.md" ./README.md
mkdir -p assets
cp "$KIT/assets/banner-mountains.png" assets/
```

Uncomment the banner image line in README.md if you want the banner visible. GitHub does not provide a native profile cover image; this image is for the README. Review your changes and push:

```bash
git add README.md assets/banner-mountains.png
git diff --cached
git commit -m 'Update Trout Stack profile'
git push
```

If you already have a profile README, review the differences before replacing it. Keep the other assets and private planning notes locally unless you want to make them public.

## 4. Security and privacy

Enable two-factor authentication and use a GitHub-provided no-reply commit email if desired. Do not publish work-related architecture, internal metrics, secrets, local network details or home infrastructure access credentials. Review the public bio and employer mention before publishing.

No changes to your GitHub account have been made by this kit.
