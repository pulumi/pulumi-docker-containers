# CHANGELOG

Container versions follow the Pulumi CLI version. Entries describe container-specific changes.

See [legacy history](.changes/legacy.md) for the changelog before automated releases,
including the original Unreleased section whose release assignments were not recorded.

## 3.284.0

Includes [Pulumi CLI 3.284.0](https://github.com/pulumi/pulumi/releases/tag/v3.284.0).

Container source: `fdb4403b7754d617f15a817452dc650f879edafa`.

## 3.283.0

Includes [Pulumi CLI 3.283.0](https://github.com/pulumi/pulumi/releases/tag/v3.283.0).

Container source: `7a7cdb729eecfa7f229af8d2fd4ee9d93bb250a9`.

## 3.282.0

Includes [Pulumi CLI 3.282.0](https://github.com/pulumi/pulumi/releases/tag/v3.282.0).

Container source: `7b2ab78db4b7f96dea80cf22b2bf44f0be73a0ca`.

## 3.281.0

Includes [Pulumi CLI 3.281.0](https://github.com/pulumi/pulumi/releases/tag/v3.281.0).

Container source: `2538955b8fd65f5c93d2faf16a97d4539faba347`.

## 3.280.0

### Features

- [pulumi-yaml] Add Debian and UBI Pulumi YAML images.

Includes [Pulumi CLI 3.280.0](https://github.com/pulumi/pulumi/releases/tag/v3.280.0).

Container source: `f6074c20c56c8761fc6c5ceab838b09510aaa792`.

## 3.279.0

Includes [Pulumi CLI 3.279.0](https://github.com/pulumi/pulumi/releases/tag/v3.279.0).

Container source: `78ff1ddf397f57a6e13915fe73f2589760389d69`.

## 3.278.0

Includes [Pulumi CLI 3.278.0](https://github.com/pulumi/pulumi/releases/tag/v3.278.0).

Container source: `f65b3cf48132b6c33cf2b698d9ea3d991ac6d5cc`.

## 3.277.0

Includes [Pulumi CLI 3.277.0](https://github.com/pulumi/pulumi/releases/tag/v3.277.0).

Container source: `08f9b673ae7c574e44bf356ecc0e11466335f24c`.

## 3.276.0

Includes [Pulumi CLI 3.276.0](https://github.com/pulumi/pulumi/releases/tag/v3.276.0).

Container source: `f4da7fdf54ac8400f5518563731af31e7b0cc485`.

## 3.275.0

### Improvements

- [pulumi] Remove temporary AWS and Google Cloud CLI CA bundle overrides now that both CLIs include updated trust stores

Includes [Pulumi CLI 3.275.0](https://github.com/pulumi/pulumi/releases/tag/v3.275.0).

Container source: `f1a2a7bb9680d283eb9399ee416668dd867dcd57`.

## 3.274.1

Includes [Pulumi CLI 3.274.1](https://github.com/pulumi/pulumi/releases/tag/v3.274.1).

Container source: `7f0e0d3ea01ca214531b225eb0fae9e57d6b2286`.

## 3.274.0

Includes [Pulumi CLI 3.274.0](https://github.com/pulumi/pulumi/releases/tag/v3.274.0).

Container source: `86cd5a04e24e36663d1a9a96b8c57183bb55b053`.

## 3.273.0

### Bug Fixes

- [all] Remove the temporary UBI CA trust workaround now that updated ca-certificates packages remove the affected eMudhra trust roots

Includes [Pulumi CLI 3.273.0](https://github.com/pulumi/pulumi/releases/tag/v3.273.0).

Container source: `8d69802ca81863d52d6c0baf4a1537165dacc638`.

## 3.272.0

Includes [Pulumi CLI 3.272.0](https://github.com/pulumi/pulumi/releases/tag/v3.272.0).

Container source: `24e07ce5be8bec15293139ae1eeace2535486432`.

## 3.271.0

### Bug Fixes

- [pulumi] Pre-install the Java language runtime, which the Pulumi CLI no longer bundles
- [pulumi-java] Pre-install the Java language runtime, which the Pulumi CLI no longer bundles

### Security

- [all] Update Go to 1.26.10, npm to 11.21.1, GoReleaser to 2.18.3, golangci-lint to 2.15.0, and aws-iam-authenticator to 0.7.23.
- [all] Update container certificate trust stores and Python packaging tools to address security findings.

Includes [Pulumi CLI 3.271.0](https://github.com/pulumi/pulumi/releases/tag/v3.271.0).

Container source: `0066e7922e7e2c6f994f9d71835e678b25968311`.

## 3.270.0

Includes [Pulumi CLI 3.270.0](https://github.com/pulumi/pulumi/releases/tag/v3.270.0).

Container source: `7871407a4b9c1bc02555b69550f96d62fcf5db95`.

## 3.269.0

Includes [Pulumi CLI 3.269.0](https://github.com/pulumi/pulumi/releases/tag/v3.269.0).

Container source: `be529e65b3ee8409ad9284f0f3b91de51325ac7d`.

## 3.268.0

Includes [Pulumi CLI 3.268.0](https://github.com/pulumi/pulumi/releases/tag/v3.268.0).

Container source: `abc2fe79833a460198810dc183158f680ef3113a`.

## 3.267.0

Includes [Pulumi CLI 3.267.0](https://github.com/pulumi/pulumi/releases/tag/v3.267.0).

Container source: `f06735b1adf012c31409de901ab5741594244b6c`.

## 3.266.0

Includes [Pulumi CLI 3.266.0](https://github.com/pulumi/pulumi/releases/tag/v3.266.0).

Container source: `6ca1d7d98c343d00c51c466bccf6e68f1ee43de5`.

## 3.265.0

Includes [Pulumi CLI 3.265.0](https://github.com/pulumi/pulumi/releases/tag/v3.265.0).

Container source: `0623906244d396d6d237e871aeb778c74a046c10`.

## 3.264.0

### Security

- [all] Run apt-get upgrade to pick up updates not baked into the base image yet

Includes [Pulumi CLI 3.264.0](https://github.com/pulumi/pulumi/releases/tag/v3.264.0).

Container source: `8f90139cac3cc6ef804b08d531e1a1f553649b5d`.
