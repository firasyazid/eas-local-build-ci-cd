# Expo EAS CI/CD Pipeline

A professional GitHub Actions CI/CD pipeline for building Expo Android applications locally using EAS (Expo Application Services).

## Overview

This workflow automates the build process for Expo Android apps, executing local builds through GitHub Actions whenever code is pushed to the `master` branch. The pipeline handles dependency installation, Android SDK setup, Kotlin configuration, and artifact management.

## Features

- **Automated Android Builds**: Automatically triggers builds on every push to the master branch
- **Local EAS Builds**: Runs builds locally using EAS CLI rather than cloud builds
- **Artifact Storage**: Automatically uploads generated AAB (Android App Bundle) artifacts to GitHub for 30 days
- **Release Management**: Creates GitHub releases for tagged versions
- **Optimized Gradle Configuration**: Pre-configured Kotlin and Gradle settings for smooth builds
- **Secure Token Management**: Uses GitHub secrets for sensitive credentials

## Quick Start

### Prerequisites

1. **Expo Account**: Create an account at [expo.dev](https://expo.dev)
2. **EAS Project**: Initialize your project with `eas init`
3. **GitHub Repository**: Set up your repository with the workflow file
4. **Secrets Configuration**: Add required secrets to your GitHub repository

### Setup Instructions

#### 1. Configure GitHub Secrets

Add the following secrets to your GitHub repository settings (`Settings → Secrets and variables → Actions`):

- **`EXPO_TOKEN`**: Your Expo authentication token
  - Generate at: https://expo.dev/settings/tokens
  - Create a new token with build scope

#### 2. Workflow File Location

Place the workflow file at:
```
.github/workflows/eas-build.yml
```

#### 3. Deploy & Build

```bash
# Push to master branch to trigger the workflow
git add .
git commit -m "Your changes"
git push origin master
```

## Workflow Steps

The pipeline executes 8 key steps:

| Step | Name | Description |
|------|------|-------------|
| 1 | Checkout Repository | Clones your repository into the runner |
| 2 | Create gradle.properties | Configures Kotlin and Gradle settings for compatibility |
| 3 | Install Expo CLI | Sets up Expo and EAS tools using your auth token |
| 4 | Install Dependencies | Runs `npm install` to install project dependencies |
| 5 | Setup Android SDK | Installs necessary Android SDK tools and libraries |
| 6 | Build Android App | Executes local EAS build for Android platform |
| 7 | Upload AAB Artifact | Stores the generated AAB file as a GitHub artifact |
| 8 | Create GitHub Release | Creates a release (triggered on tag push) |

## Build Output

### Generated Artifacts

- **AAB File**: `app-release.aab` (Android App Bundle)
  - Ready for Google Play Store submission
  - Retention: 30 days on GitHub
  - Download from: Actions → Artifacts section

### Artifact Management

- Artifacts are automatically generated and uploaded after successful builds
- Artifacts are retained for 30 days and then automatically deleted
- Download from the GitHub Actions run details

## Configuration

### Gradle Configuration

The workflow automatically creates `android/gradle.properties` with:

```properties
org.gradle.project.kotlin.version=1.9.24
kotlin.version=1.9.24
compose.kotlinCompilerExtensionVersion=1.5.14
android.useAndroidX=true
android.enableJetifier=true
org.gradle.jvmargs=-Xmx4096m -XX:MaxMetaspaceSize=512m
```

These settings ensure:
- Kotlin compatibility
- Jetifier support for legacy libraries
- Optimized memory allocation
- Parallel builds for faster execution

### Build Profile

The workflow uses the `production` profile configured in your `eas.json`:

```json
{
  "build": {
    "production": {
      "android": {
        "buildType": "release"
      }
    }
  }
}
```

## Trigger the Workflow

### Automatic Triggers

- **Push to master**: Every commit to the master branch triggers a build

### Manual Triggers (Optional Setup)

To enable manual triggering, add to `eas-build.yml`:

```yaml
on:
  push:
    branches:
      - master
  workflow_dispatch:  # Add this for manual trigger
```

Then use: `Actions → EAS Android Build → Run workflow`

## EAS Configuration

Ensure your `eas.json` is properly configured:

```json
{
  "cli": {
    "version": ">= 5.0.0"
  },
  "build": {
    "production": {
      "android": {
        "buildType": "release"
      }
    }
  },
  "submit": {
    "production": {
      "android": {
        "track": "internal"
      }
    }
  }
}
```

## Security Best Practices

1. **Token Security**
   - Never commit tokens to version control
   - Rotate tokens regularly
   - Use GitHub Secrets exclusively

2. **Permissions**
   - The workflow has `contents: write` for release creation
   - Ensure only trusted code is pushed to master

3. **Build Artifacts**
   - Review build output before production release
   - Test AAB files before Play Store submission

## Troubleshooting

### Build Failures

#### Kotlin Version Conflict
```
Error: Kotlin version mismatch
Solution: The workflow auto-configures gradle.properties with compatible versions
```

#### OutOfMemory Errors
```
Error: Java heap space
Solution: JVM args are pre-configured (-Xmx4096m) for sufficient memory
```

#### Expo Token Issues
```
Error: Invalid or expired EXPO_TOKEN
Solution: 
1. Verify token in GitHub Secrets
2. Regenerate token at https://expo.dev/settings/tokens
3. Update GitHub Secrets with new token
```

#### Android SDK Issues
```
Error: Android SDK not found
Solution: Workflow auto-installs SDK. Check runner logs for details
```

## Testing the Build

### Local Testing (Before Push)

```bash
# Install dependencies
npm install

# Build locally
eas build --platform android --profile production --local

# Or use the exact workflow command
eas build --platform android --profile production --local --non-interactive --output=app-release.aab
```

### Run on GitHub Actions

Simply push to master and monitor in the Actions tab.

## Monitoring Builds

1. Go to your GitHub repository
2. Click **Actions** tab
3. Select **EAS Android Build** workflow
4. View real-time build logs
5. Download artifacts after completion

## Integration with Play Store

After successful build:

1. Download the `app-release.aab` artifact
2. Sign in to [Google Play Console](https://play.console.google.com)
3. Navigate to your app → Release → Production
4. Upload the AAB file
5. Fill release notes and submit for review

Or automate with EAS Submit:

```bash
eas submit --platform android --profile production
```

## Additional Resources

- [Expo Documentation](https://docs.expo.dev)
- [EAS Build Documentation](https://docs.expo.dev/build/introduction/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Android App Bundle Guide](https://developer.android.com/guide/app-bundle)

## Tips & Tricks

- **Speed Up Builds**: Enable caching by adding Node dependencies cache
- **Parallel Jobs**: Add multiple platforms (iOS) for simultaneous builds
- **Slack Notifications**: Add notifications on build success/failure
- **Version Tagging**: Use semantic versioning for releases

## License

Specify your license here (e.g., MIT, Apache 2.0)

## Support

For issues or questions:
- Check the [Troubleshooting](#-troubleshooting) section
- Review GitHub Actions logs
- Visit [Expo Community Forums](https://forums.expo.dev)

---

**Last Updated**: February 2026  
**Workflow Version**: 1.0  
**Maintained By**: Your Team
