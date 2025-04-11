# Candidate photos that are not theirs

Some remote applicants use borrowed identities. This page covers photo checks as one small step.

## Decisions

**Use the provider's snippet unchanged.** The script tag and the attribution line stay exactly as supplied.

**Keep the referral code in one place.** `{% face_search_widget %}` and `{% ai_detector_widget %}` render the snippets using `settings.FACESEEK_REF`. The HTML builder is plain Python so it is tested without a Django project.

**Be upfront about limits.** Follow your local employment law on any candidate checking.

**Small.** The tags return marked-safe HTML; the referral code is cleaned first so that stays safe.

## Using it

1. Copy `faceseek_widgets/` into your project and add it to `INSTALLED_APPS`.
2. Set `FACESEEK_REF = "YOURCODE"` in settings.
3. `{% load faceseek_widgets %}` in a template.

```bash
pytest
```

## Snippet

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## Open questions

- Class-based view example
- Admin-editable referral code
- Wagtail block

## Related

For a quick hosted comparison, the FaceOnLive Face-Search-Online Space is at https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/.

A similar-looking face is not proof of identity. Notes on responsible use: [docs/NOTES.md](docs/NOTES.md).

MIT
