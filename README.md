# capture-thought-action

Turn any GitHub workflow event into a [ThoughtBridge](https://thoughtbridge.io) thought.

The action synthesizes your text into speech, uploads it through the same
capture pipeline the apps use, and a new thought appears on your phone,
watch, and desktop - transcribed, summarized, and filed like anything you
would have spoken yourself. Your product tells you about your systems in
its own voice.

The classic use: a nightly test suite that pages you by dropping a thought
in your inbox when it fails.

## Usage

```yaml
- name: Tell ThoughtBridge the suite failed
  if: failure()
  uses: ThoughtBridge/capture-thought-action@v1
  with:
    api-key: ${{ secrets.THOUGHTBRIDGE_API_KEY }}
    text: >-
      The nightly end to end suite failed on ${{ github.repository }}.
      Check the workflow run for details.
```

## Setup

1. In the ThoughtBridge app: Settings > API keys > create a key with the
   `read_write` scope. Scope it to a project and thoughts land in that
   project; leave it unscoped and they land in your inbox. A dedicated
   "Ops" project keeps alerts out of your ideas.
2. Add the key as a repository secret (the key IS the access - treat it
   like a password).
3. Add the step above wherever something is worth a thought - `if: failure()`
   on a test job, after a deploy, on a schedule.

## Not on GitHub Actions?

The action is three API calls - any script can do the same:

```bash
espeak-ng -w thought.wav "Backups completed, 42 gigabytes."
CREATE=$(curl -sf -X POST "$TB_API_URL/captures/upload-url" \
  -H "Authorization: Bearer $TB_API_KEY" -H 'Content-Type: application/json' \
  -d '{"fileName":"thought.wav","contentType":"audio/wav","sourceDevice":"api","enforceSizeLimit":true}')
# PUT the wav to .uploadUrl, sending every .uploadHeaders entry as a header
# (the file must be at most .maxBytes), then POST
# /captures/{captureId}/complete-upload with {"durationSeconds": <n>} -
# see https://thoughtbridge.io/docs
```

## License

MIT
