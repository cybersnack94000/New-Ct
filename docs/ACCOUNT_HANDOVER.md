# ChinaTown | Account handover
28 December 2026 · Pacific time · Task 13

## Start here

Work only in [cybersnack94000/New-Ct](https://github.com/cybersnack94000/New-Ct) on main. The only approved live destination is [ChinaTown C01](https://chinatown-c01.onrender.com/). Keep that exact address. Do not create another site, rename a service, resume a suspended copy or publish to a preview.

**Immediate objective** — Verify access to the existing C01 service, test the saved Task 13 changes and deploy them there. The user requested deployment. No successful C01 release has been verified. The later request about reflections remains open.

## What was carried over

- New-Ct began as an empty repository. A one-time GitHub Actions import copied the main branch file snapshot from smarthome94000/ChinaTown at bf9353c6da2f05f992da3802a9b6d8a2c0c11bbf. The first run encountered a branch update. The second succeeded after comparing Git trees. This was a snapshot, so separate branches and earlier history were not migrated. Do not rerun the import.
- Task 40 was included. All one-way signs, including Wentworth, were temporarily removed. Preserve that decision.
- [Last verified game commit](https://github.com/cybersnack94000/New-Ct/commit/c8849b9db3f788e23fc549f3d93c4679bbd5aa72) is c8849b9db3f788e23fc549f3d93c4679bbd5aa72. This handover is a later documentation change. Fetch current main before editing and preserve newer work.

## Task 13 | Saved changes

| Commit | File | Change |
| --- | --- | --- |
| 14569b9 | public/waymo-lights.js | Increase nominal range from 80 to 140 feet and move the road illumination start one foot closer. Increase sampling near the vehicle. |
| aa61d1c | public/game.js | Hide the reticle while riding. Keep the orbit rule and restore normal visibility on exit. Refresh the lighting import. |
| 9d415fe | public/waymo-lights.js | Set downward pitch to 10 degrees, cone half-angle to 37.057 degrees and spotlight penumbra to 0.85. |
| c8849b9 | public/index.html | Refresh the game script URL so clients request the updated module. |

GitHub file contents were read back and checked. No completed build, automated test suite, visual playtest or live deployment was verified in the previous session.

### Lighting details

World units are metres. Range is 42.672 m. Lamp height is 0.68 m and road Y is 0.059 m. On level ground the calculated centerline starts about 1.90 ft ahead of the lamp, previously 2.90 ft. The physical lamps stayed in place. The far limit calculates to about 140 ft. Falloff and obstacles affect visible brightness. The wider cone may spill sideways, so inspect it at night.

The user described lights appearing blocked when hitting cars and objects. No dedicated material reflection change has been saved. Inspect createWaymoLights, headlightPose, groundBeamInterval, beamStrength and clippedDistance. Nearby lights use shadowed spotlights. Distant lights use clipped road geometry that alone cannot light vertical surfaces. Compare both paths before changing material settings. Check for self-shadowing and overly large blocker bounds. Keep solid objects opaque, with light visible on the facing surface and shadow behind. Aim for highlights on glossy paint and a softer response on matte objects. Track this follow-up under Task 13 separately from the saved release.

## Access and deployment

1. Sign into the next account and confirm GitHub access to New-Ct and permission to deploy the existing C01 service. Use authorized connections. Never put credentials or deploy hooks in the repository.
2. The previously connected Render workspace showed only two suspended ChinaTown sites, chinatown-94108 and chinatown-task-21, both linked to the old repository. Leave both untouched. The supplied dashboard lookup returned 404 in that workspace. Public browsing also failed from the previous session. Neither observation establishes an outage.
3. Locate C01 in the owning Render workspace. Match the exact public hostname before changing anything. If absent, request access to that workspace and stop deployment. Record the current branch, repository, build settings, auto-deploy state and last healthy deployment for rollback.
4. Confirm C01 uses New-Ct main. If it still points elsewhere, verify the service identity and permission to change its source in place. Changing the source could start a build. Preserve the hostname. If an in-place change is unavailable, report the blocker and leave the service intact.
5. Test the release before publishing. From the repository root, use npm ci if a matching lockfile exists, otherwise npm install. Then run the following commands and inspect each result.

```sh
npm test
npm run build
npm start
```

Open http://localhost:4173/ unless PORT is set. The project uses Three.js 0.170.0. The build script runs node build.mjs and publishes static files into dist. A suitable Render build command is `npm install --no-audit --no-fund && npm run build` with publish directory `dist`. These are project-derived settings. Existing C01 settings remain unverified.

6. Inspect failures individually, including any tests that encode previous lighting values. Keep regression coverage for occlusion and car controls. Check for an existing automatic deployment before triggering a manual one. Deploy the tested revision once. Verify the commit and successful Render status.
7. Open the exact C01 URL in a fresh browser session. Check the game loads, assets return successfully and the console has no new errors. If the release breaks gameplay, restore the recorded healthy release on the same service and document the failure.

## Acceptance checks

- [ ] At night on a straight level road, inspect the near edge, distance, glare and beam width from inside and outside the car. Verify the 10-degree aim and gradual fade.
- [ ] Approach a parked car, wall and pedestrian. Check for abrupt cutoffs, light leaks and missing surface highlights. Compare nearby and distant vehicles.
- [ ] Enter a car, switch seats, exit and re-enter. Crosshair stays hidden while riding and returns on foot. Orbit stays clear.
- [ ] Switch night to day and back. Check performance in traffic and confirm the scene still loads after refresh.
- [ ] Repeat on live C01. Record tested commit, deployment result, remaining reflection issues and next action in the next checkpoint.

## C01 archive awaiting inspection

The user supplied `Chinatown · C.0.1_files.rar` separately in chat. The workspace failed before extraction. Its contents, completeness and relationship to the live version remain unknown. The archive is not bundled with this handover.

If the attachment is available, list its contents first. Compare any saved game and lighting scripts with the Task 13 files above, including the script version strings, headlight range, pitch and reticle behavior. Record differences before considering changes. A saved page alone cannot establish which GitHub commit Render deployed. Keep New-Ct main as the working source.

## Resume prompt

Continue ChinaTown Task 13 in cybersnack94000/New-Ct main only. Read this handover, check for newer commits, test the saved headlights and car reticle, and deploy only to the existing chinatown-c01.onrender.com service. Keep all other sites untouched. Report separately what is saved, tested and live.
