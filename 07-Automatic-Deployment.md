This chapter describes how to automatically deploy from GitHub to METANET (Plesk).

Docu written with help of ChatGPT (see [link to chat](https://chatgpt.com/share/690996e4-cc28-8010-a246-c6f612f4454c))

# Plesk
1. Go to Websites & Domains → Git → Add Repository.
1. Choose Clone from remote repository.
1. Enter your repo URL (HTTPS or SSH) and choose the branch (e.g., main).
1. Deployment mode:
   1. Automatic: Plesk deploys on every push (requires webhook).
   1. Manual: you click Pull/Deploy in Plesk when ready.
1. Deployment path: usually your document root (e.g., httpdocs). If your repo root isn’t your web root, set document root accordingly (e.g., httpdocs/public) or adjust Plesk’s docroot to point at a subfolder in the repo.

## Private repos (SSH)
In the repo settings in Plesk Git, click SSH keys (or Repository Settings → Deploy keys) and copy the public key.
Add it as a Deploy key in GitHub/GitLab/Bitbucket.

## Webhook (for Automatic deployment)
After adding the repo, Plesk shows a Webhook URL. Copy it.
In your Git host, add it to the repo’s Webhooks (trigger on “Push”).

## Composer & build steps
If your app uses Composer:
* Install the PHP Composer extension in Plesk (if not already there).
* Plesk will detect composer.json in your repo path. Use Websites & Domains → PHP Composer to run:
* Install dependencies (composer install --no-dev --prefer-dist --no-interaction --optimize-autoloader)
* You can also wire this into deployment:

### .plesk.yml
Add a .plesk.yml at the repo root to define deploy steps. Example (Laravel-style):
deploy:

```yaml
  - cd httpdocs
  - php composer.phar install --no-dev --prefer-dist --no-interaction --optimize-autoloader
  - php artisan migrate --force
  - php artisan config:cache
  - php artisan route:cache
```

Plesk detects this file and executes the commands on each deployment.