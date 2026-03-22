# Image Upload & Display Setup Guide

## Issue Fixed ✅

**Problem:** Images uploaded to the project were not displaying.

**Root Cause:** Missing symbolic link from `public/storage` to `storage/app/public`.

**Solution:** Run the following command to create the symlink:

```bash
php artisan storage:link
```

## How It Works

### Storage Configuration

The Laravel filesystem is configured in `config/filesystems.php`:

```php
'public' => [
    'driver' => 'local',
    'root' => storage_path('app/public'),
    'url' => env('APP_URL').'/storage',
    'visibility' => 'public',
    'throw' => false,
],
```

### Upload Process

When images are uploaded via the School form, they are stored to the `public` disk:

```php
// In SchoolController.php
$photos[] = $photo->store('schools/photos', 'public');
```

This saves files to: `storage/app/public/schools/photos/`

### Display Process

In the views, images are displayed using the asset helper:

```blade
{{ asset('storage/' . $school->first_photo) }}
```

This generates URLs like: `/storage/schools/photos/filename.jpg`

### The Symlink

For these URLs to work, a symbolic link must exist:
- **Link Location:** `public/storage` (created symlink)
- **Target:** `storage/app/public` (actual storage location)

When a user requests `/storage/schools/photos/filename.jpg`, the symlink automatically redirects to `storage/app/public/schools/photos/filename.jpg`.

## After Deployment

When deploying to production or a new environment, always run:

```bash
php artisan storage:link
```

This is typically done as part of deployment scripts or migrations.

## Verification

To verify the symlink is working:

```bash
# Check if symlink exists
ls -la public/storage

# Test accessing an image
curl http://localhost/storage/schools/photos/filename.jpg
```

## Key Files

- **Upload Handler:** `app/Http/Controllers/SchoolController.php` (store, submitAfterPayment methods)
- **Model:** `app/Models/School.php` (photos attribute)
- **Filesystem Config:** `config/filesystems.php`
- **Views:** `resources/views/welcome.blade.php` (image display)

