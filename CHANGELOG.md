# Changelog

All notable changes to cccsss, newest first. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions and dates match the releases on npm.

## [Unreleased]

### Changed

- Docs: README rewritten in plain English, with a share and support footer and links to more apps on OpenStore.

## [2.0.1] - 2026-10-06

### Added

- Press `r` to run the resume command for a session directly, instead of only copying it.

### Changed

- Docs: contributing section, funding link and Sponsor button.

## [2.0.0] - 2026-09-18

### Added

- First release on npm (`npm install -g cccsss` or `npx cccsss`): browse your Claude Code sessions and get the exact command to resume any of them.
- Rewritten in pure Node.js with zero dependencies: same screens, keys, resume commands and delete guards as the earlier Go version.
- Settings from the old ccss and ccsessions config folders are still read, so saved mode and sort carry over.
