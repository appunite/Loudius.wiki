## Description

- **Purpose**: Check how the Paparazzi library with automatic snapshot tests with Showkase lib works in bigger projects.
- **Goal**: To resolve if automatic snapshot tests from previews can be used in production projects.
- **Method**: Implement around 2000 snapshot tests.

Source:
- **branch** : experiment/snapshot-testing-large-project-simulation
- https://github.com/appunite/Loudius/pull/112


## Result
Recording almost 2000 snapshots on CI took under 4 minutes, which is great speed. Here you can see [the GitHub action](https://github.com/appunite/Loudius/actions/runs/5177042296/jobs/9326641936). 

## How
By creating 10 configurations for different devices and for each one snapshots were made for dark mode, light mode and 3 different font sizes.  [This resulted in almost 2000 snapshots.](https://github.com/appunite/Loudius/pull/112) 