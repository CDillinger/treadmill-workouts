# treadmill-workouts

Planned workouts for the Treadmill Control app on the NordicTrack console. One YAML file per
workout in `workouts/`. Edit here (Mac or the GitHub phone app); the treadmill app downloads them.

Format: see `docs/workout-format.md` in `CDillinger/treadmill-control`. Quick example:

```yaml
name: Intervals 4x half-mile
segments:
  - { distance: 0.25 mi, speed: 3.5, incline: 1, label: Warm-up }
  - repeat: 4
    segments:
      - { distance: 0.5 mi, speed: 6.5, incline: 1, label: Run }
      - { distance: 0.25 mi, speed: 4.0, label: Recover }
cooldown: default   # 1 min ramp down to 3.0 mph, 1 min walk, then stop
```

Check files before pushing (from a `treadmill-control` checkout):
`scripts/validate-workouts.sh -v ../treadmill-workouts/workouts`
