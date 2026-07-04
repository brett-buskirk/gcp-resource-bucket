# Roadmap

This is a small, single-purpose Terraform utility: it stands up a public GCS bucket, uploads a
file, and hands back a download link. It works and is essentially feature-complete. The list
below is honest nice-to-haves, not a commitment.

## Maintenance

- Keep the `hashicorp/google` provider and `.terraform.lock.hcl` current.
- The bucket is intentionally public — keep the warning in the README prominent.

## Possible improvements

- [ ] Drop the hardcoded `content_type = "application/pdf"` in favor of a `content_type`
      variable (or auto-detect) so non-PDF files upload cleanly.
- [ ] Make the bucket `location` configurable via a variable instead of the hardcoded `"US"`.
- [ ] Optionally set an object TTL / lifecycle rule so shared files expire automatically.
