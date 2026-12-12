# Stable release 1.2.1

The Marketplace and GitHub both list 1.2.0 as the latest release. The prepared
1.2.1 patch includes the Bedrock credential recovery fix from #54. The extension
must keep its VS Code 1.98 support floor and its existing model access checks.

- [x] Review #65 and compare its hosted VSIX with the base. Only the development
      dependencies in the packaged manifest changed. The merged tree at
      `2250543` matches the reviewed head.
- [x] Verify the frozen install, audit, typecheck and unit suite. All 57 files
      passed with 2,094 passing tests and two existing skips.
- [x] Correct the publication date, document the recent toolchain updates and
      match the Biome schema to the installed CLI.
- [x] Check lint and the final stable package. All ten VSIX entries match #65
      except the changelog. The extension bundle and defaults also match the
      [desktop-tested October candidate](../docs/verification-1.2.1/README.md).
- [x] Verify both stable and 1.98.2 extension hosts. The
      [merged dependency run](https://github.com/cutler-sg/sensible-claude-code-defaults/actions/runs/48911842057)
      passed both hosts on macOS, Ubuntu and Linux without a keyring.

Before tagging, verify the release PR and the merged commit. The macOS runner
never acquired the original #65 job. The successful run on the identical
merged tree provides coverage for that platform.

Record the publication result on the GitHub release. Attach the Release
workflow's exact VSIX and check the Marketplace version and stable channel.
