# AI Agent Workflow for Ironman Training Analytics Dashboard

![Hermes Agent](https://img.shields.io/badge/Hermes%20Agent-075985) ![Claude](https://img.shields.io/badge/Claude-D97757?logo=claude&logoColor=white) ![Tailscale](https://img.shields.io/badge/Tailscale-242424?logo=tailscale&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E) ![Lambda](https://img.shields.io/badge/Lambda-FF9900) ![S3](https://img.shields.io/badge/S3-569A31)

After every workout, I text my AI agent, Hermes, and it updates my training dashboard on its own.<br />
This is the <a href="https://training-analytics-seven.vercel.app/"><u>dashboard</u></a> Hermes updates. The skill I used to teach my Hermes Agent how to log workouts is attached below.

## <a href="https://github.com/andrewkelly456/training-analytics"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/note-dark.svg"><img align="right" src="docs/note.svg" alt="Note: Check my dashboard readme file to better understand how AWS works in this project."></picture></a> Architecture

![Architecture diagram](docs/architecture.svg)

## How It Works

1. I text the agent from my phone, for example to log a workout.
2. The message reaches Hermes, the AI agent, which runs on my home PC through a gateway.
3. Hermes updates the workout CSV.
4. Hermes sends the updated file to the dashboard's API with a `PUT /csv` request and a secret key.
5. The API checks the key and the file, then replaces the saved copy in S3.
6. The dashboard checks for new data every 15 seconds, so the new numbers appear without a reload.

## Design Decisions

- **The secret key stays out of the instructions.** The agent reads it from an environment variable on my PC, so the key never appears in a prompt or in this repository.
- **The API does the checking, not the agent.** It rejects a wrong key, an oversized file, or a file with no valid workouts, so a bad agent run can't corrupt the saved data.
- **The agent can only replace one file.** `PUT /csv` is the only thing it is allowed to do, so it can't read or change anything else.
- **Texting is the interface.** I can log a workout from my phone without opening a laptop or the dashboard.

## Agent Instructions (agent skill)

````text
---
name: workout-log-dashboard
description: Use when user reports a workout. Log it, publish via API.
---

# Workout Log Dashboard

Log a finished workout to a CSV, publish the whole file to the API, verify it,
and reply briefly.

**Trigger:** the user reports a finished workout, e.g. "ran 5 miles at 8:00 pace".

## Configuration

| Setting | Value |
|---|---|
| Master CSV | `~/Desktop/workouts/workouts.csv` |
| API endpoint | `https://b3u4ztlm19.execute-api.us-east-2.amazonaws.com/csv` (`GET` reads, `PUT` replaces) |
| Upload key | shell environment variable `TRAINING_UPLOAD_KEY` |

Never use the dashboard's Upload button. Always publish through the API.

## CSV format

Header, exactly: `date,activity_type,duration_min,distance,distance_unit,avg_hr`
Example row: `2026-12-29,run,40,5,mi,`

| Field | Rule |
|---|---|
| `date` | `YYYY-MM-DD`, today's local date unless the user gives one |
| `activity_type` | `swim`, `bike` or `run` only. For other sports, tell the user and don't add a row |
| `duration_min` | Number > 0. Convert hours to minutes. Distance x pace (5 mi @ 8:00 = 40) |
| `distance_unit` | Swim: `yd`. Bike and run: `mi` |
| `distance` | 1 km = 0.621371 mi, 1 mi = 1760 yd. Round to 2 decimals |
| `avg_hr` | Whole number or blank. Never invent a value |

If the activity, duration or distance is missing, ask before writing.

## Steps

1. **Read the CSV.** If an identical row already exists, tell the user and stop.
2. **Append the row.** Never alter or delete other rows.
3. **Publish the whole file.** Never send a partial file.
   ```bash
   curl -X PUT "https://b3u4ztlm19.execute-api.us-east-2.amazonaws.com/csv" \
     -H "X-Upload-Key: $TRAINING_UPLOAD_KEY" \
     --data-binary "@$HOME/Desktop/workouts/workouts.csv"
   ```
   Success looks like `{"imported":N,"failed":0}`.
4. **Verify.** `curl -s "https://b3u4ztlm19.execute-api.us-east-2.amazonaws.com/csv"` must match the local file.
5. **Reply** with what was added and the new row count.

## Upload key

- Never print, log, write down or paste the key.
- **401:** stop and tell the user. **400:** the file is broken, show the problem.
  No retries.
- Check it is set without printing it:
  `[ -n "$TRAINING_UPLOAD_KEY" ] && echo set || echo missing`

## Rules

No git commit or push. Touch no other files. On a failure, show the error and stop.
````
