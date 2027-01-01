# Publish this kit to your GitHub repository

The GitHub connection available to the assistant could read the repository but GitHub rejected its file-write requests. Use the commands below from your Mac to publish the prepared files with your own GitHub authentication.

1. Download `horse-code-brand-kit-v1.zip`.
2. Open Terminal and run:

```bash
cd ~/Downloads
git clone https://github.com/Gabbykoms/horse-code-brand-kit.git horse-code-brand-kit-repo
unzip horse-code-brand-kit-v1.zip -d /tmp
cp -R /tmp/horse-code-brand-kit/. ~/Downloads/horse-code-brand-kit-repo/
cd ~/Downloads/horse-code-brand-kit-repo
git add .
git commit -m "Add initial HORSE_CODE brand kit"
git branch -M main
git push -u origin main
```

If Git asks you to authenticate, complete the GitHub sign-in flow. After the push, refresh the repository page to see the files.
