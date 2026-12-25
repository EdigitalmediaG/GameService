# Repository guide — GameService

## Purpose
Android sample application demonstrating Huawei Game Service Kit integration. This repository is independent from the RÉQUIEM and PUPO projects.

## Source layout
- `app/`: Android application module, source, resources and tests.
- Root Gradle files: project build configuration and wrapper.
- `images/`: README demonstration image.

## Working rules
- Keep Huawei Game Service sample code and credentials isolated to this repository.
- Never commit `agconnect-services.json`, signing keys, tokens or other secrets.
- Make changes on a feature branch and submit a pull request to `master`.
- Record Android Studio, JDK and Android SDK requirements when they change.
- Run available unit and instrumentation tests; state clearly when device/HMS validation has not been performed.

## Current documentation boundary
The root README remains the primary setup guide. This guide describes repository ownership and contribution boundaries; it does not certify a successful build or device run.
