# VCMI 1.7.5 — Magical Luck test build

This repository contains a patch and a GitHub Actions workflow for building a Windows x64 installer of VCMI 1.7.5 with the experimental Magical Luck mechanic.

## Mechanics in this prototype

- Magical Luck requires the casting hero to have the Luck secondary skill.
- Basic / Advanced / Expert Luck gives a 10% / 20% / 30% chance.
- Army Luck bonuses are not used.
- One roll is made per spell cast, not per target.
- On success, damage from the spell is doubled, including chained damage.
- The existing GOOD_LUCK battlefield effect and sound are played near the casting hero portrait before the spell animation.

## Build

Open the **Actions** tab and run **Build VCMI 1.7.5 — Magical Luck (Windows)** using **Run workflow**. The workflow checks out the official `1.7.5` source and its submodules, applies the patch, builds with MSVC/Conan, and creates a Windows x64 installer.

When the run succeeds, download the artifact named `VCMI-Magical-Luck-1.7.5-Windows-x64` from the workflow run page.

This is an experimental, unverified gameplay change. The first successful CI build will confirm compilation and packaging; in-game behavior and visual timing still require testing.
