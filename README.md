# GCP Resource Bucket

**A small Terraform project that provisions a Google Cloud Storage bucket and publishes a file to it for temporary public download.**

Point it at a local file (a PDF, by default), run `terraform apply`, and it creates the bucket, uploads the object, and returns a public link anyone can download from. `terraform destroy` cleans it all up.

> ⚠️ **This bucket is public by design.** The uploaded object is granted `roles/storage.objectViewer` for `allUsers`, so anyone with the link can fetch it. Use it for deliberate, temporary public sharing — never for anything sensitive.

## What it creates

- A `google_storage_bucket` — US multi-region, `force_destroy` enabled for clean teardown.
- A public-read IAM binding (`allUsers` → `objectViewer`).
- A `google_storage_bucket_object` uploaded from a local path.
- **Output:** `resource_link` — the object's download URL.

## Stack

Terraform · Google Cloud Storage

## Prerequisites

- A GCP project and a **service-account JSON key** (kept out of version control).
- Local `terraform`.

## Usage

Create a gitignored `terraform.tfvars`:

```hcl
project          = "<gcp-project-id>"
credentials_file = "<path-to-service-account.json>"
resource_name    = "<object-name-in-bucket>"
resource_path    = "<local-path-to-file>"
bucket_name      = "<globally-unique-bucket-name>"
# region / zone default to us-central1 / us-central1-c
```

Then:

```bash
terraform init
terraform plan
terraform apply          # prints resource_link
```

## Teardown

```bash
terraform destroy        # force_destroy removes the bucket and its contents
```

---

Built by [Brett Buskirk](https://brett-buskirk.dev).
