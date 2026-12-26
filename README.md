<!-- adc-guide-date=2026-12-26 -->
# Build a reviewable video draft with Maestro

Suppose your docs team needs a 20-second vertical clip that teaches new users how to export a CSV. The API can render the draft; your application still needs to track the job and your team still needs to approve the result. This tutorial adapts the workflow from Ace Data Cloud into a small submit → query → review loop.

## 1. Make the brief testable

Write down the audience, the one action you want them to take, the format, and what the video must not imply. Our fictional product has an **Export CSV** button on the **Reports** page. The clip should show that one path and nothing else. Ask for a schematic UI, not a replica of a real screen you haven't supplied.

For a dry run you only need Python 3. For a live run you need `curl`, `jq`, and an Ace Data Cloud API key with Maestro access available as `ACE_DATA_CLOUD_API_KEY`. Live video creation may incur charges; the dry run below makes no network requests.

```bash
cat > brief.json <<'JSON'
{
  "action": "generate",
  "scenario": "narrated",
  "aspect": "9:16",
  "duration": 20,
  "langs": ["en"],
  "prompt": "Make a 20-second English tutorial for first-time users. Open with 'Need a copy of your report?' Show a schematic Reports page, highlight the button labeled Export CSV, then show a generic CSV file icon. Use concise captions and a calm voice. End with 'Open Reports and choose Export CSV.' Do not show customer data, invent other controls, or promise export speed."
}
JSON
python3 -m json.tool brief.json
```

Expect formatted JSON with a 20-second target, vertical aspect, and one output language. This validates JSON syntax only, not API access or the rendered result. If you later add a reference via `file_urls`, use cleared assets and keep customer data and credentials out of the files and URLs.

## 2. Submit once, save the task ID

Run this only when you intend to create a live render. Use a separate working directory per version so the response below can't overwrite the record for an older job.

```bash
: "${ACE_DATA_CLOUD_API_KEY:?Set your Ace Data Cloud API key first}"
rm -f submission.json
curl --silent --show-error --fail-with-body --max-time 30 \
  'https://api.acedata.cloud/maestro/videos' \
  -H "Authorization: Bearer ${ACE_DATA_CLOUD_API_KEY}" \
  -H 'Content-Type: application/json' \
  --data-binary @brief.json > submission.json &&
  jq -er 'select(.success == true) | .task_id | strings | select(length > 0)' submission.json
```

A successful submission returns HTTP `201` and a `task_id`, not a playable video. Keep the brief, response, and `trace_id` together. If the submission times out, don't automatically send a second creation request: the first may already have created a job.

## 3. Query the existing job

Re-run this block every 5–10 seconds while the job is in progress. Stop on `succeeded` or `failed`; if you reach your own wait limit, save the ID and resume querying it later rather than creating a replacement.

```bash
TASK_ID=$(jq -er 'select(.success == true) | .task_id | strings | select(length > 0)' submission.json) &&
  jq -n --arg id "$TASK_ID" '{id:$id,action:"retrieve"}' |
  curl --silent --show-error --fail-with-body --max-time 20 \
    'https://api.acedata.cloud/maestro/tasks' \
    -H "Authorization: Bearer ${ACE_DATA_CLOUD_API_KEY}" \
    -H 'Content-Type: application/json' --data-binary @-
```

The task can progress through `pending`, `planning`, and `producing`. Inspect the returned task record and its result when it reaches a terminal state. On success, save the video URL with the task ID; on failure, retain the error and trace ID for diagnosis. Polling does not consume credits. In a web app, run polling in a worker with a deadline, and let the UI read the last saved status from your application.

## 4. Review before publishing

- Watch once on mute. Can a new user follow the captions, and do they fit inside the vertical frame?
- Watch again with sound. Check that the shot highlights **Export CSV** when the narrator says it, and that music doesn't mask the instruction.
- Verify the UI labels, claims, and asset rights. A successful render isn't approval to publish.

Record the reviewer and approved task ID. For a single caption correction, open a new `edit` task with the old ID as `ref_task_id`; use `remix` for a different presentation or `extend` for a new ending. Keep the parent and child IDs. A local change may alter pacing elsewhere, so put the new version through the same review.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| `400` when creating | Confirm that `prompt` is present, `duration` is 5–300, `aspect` is supported, and `langs` contains one value. For revisions, include `ref_task_id`. |
| `401` or `403` | Check the key, Maestro access, and available balance. Don't log the bearer header. |
| `429` | Slow down requests and honor `Retry-After` when present. Don't retry creation blindly. |
| Empty task record or `404` | Check the submitted ID and that you're querying under the account that created it. |
| Video rendered but the instructions are wrong | Correct the brief or add an approved reference. Render a new version and review it before replacing anything. |

## Sources

- Ace Data Cloud — [From One Brief to a Finished Video: A Practical Workflow](https://platform.acedata.cloud/blog/from-one-brief-to-a-finished-video?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=maestro_video_workflow_readme_source_blog)
- Ace Data Cloud — [Maestro Video Generation API](https://docs.acedata.cloud/zh-Hans/guides/maestro/maestro_videos?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=maestro_video_workflow_readme_docs) and [Maestro Task Query API](https://docs.acedata.cloud/zh-Hans/guides/maestro/maestro_tasks?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=maestro_video_workflow_readme_docs)
