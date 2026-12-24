---
title: Storage
nextjs:
  metadata:
    title: Storage
    description: File upload and storage in Nestled — local, S3 (and S3-compatible), Cloudinary, ImageKit, and Google Cloud Storage, with content-based type checks, private buckets, signed URLs, and GraphQL mutations.
---

Nestled includes a pluggable file upload and storage system that supports five providers. Switch between them with a single environment variable -- your application code stays the same. Uploads are type-checked from their content, stored where the server decides, and private unless they are meant for anyone to see.

---

## Quick start

### Development (no setup)

```env
STORAGE_PROVIDER=local
LOCAL_STORAGE_PATH=./uploads
```

Files are written to the `./uploads` directory on the API's disk and served from `/uploads`. `local` is the default and is for development only (see [`local` is for development only](#local-is-for-development-only)).

### Production

Pick a provider and set its credentials on the API service:

```env
# AWS S3 or an S3-compatible service (MinIO, Cloudflare R2, DigitalOcean Spaces, Railway Storage Buckets)
STORAGE_PROVIDER=s3
AWS_ACCESS_KEY_ID=your_key
AWS_SECRET_ACCESS_KEY=your_secret
AWS_S3_BUCKET=your-bucket
AWS_S3_REGION=us-east-1
# For anything other than AWS:
# AWS_S3_ENDPOINT=https://s3.example.com
```

```env
# Cloudinary
STORAGE_PROVIDER=cloudinary
CLOUDINARY_CLOUD_NAME=your-cloud
CLOUDINARY_API_KEY=your-key
CLOUDINARY_API_SECRET=your-secret
```

```env
# ImageKit
STORAGE_PROVIDER=imagekit
IMAGEKIT_PUBLIC_KEY=your-public-key
IMAGEKIT_PRIVATE_KEY=your-private-key
IMAGEKIT_URL_ENDPOINT=https://ik.imagekit.io/your-id
```

```env
# Google Cloud Storage
STORAGE_PROVIDER=gcs
GCS_PROJECT_ID=your-project
GCS_BUCKET=your-bucket
GCS_KEY_FILE=./path-to-service-account-key.json
# or set GOOGLE_APPLICATION_CREDENTIALS instead of GCS_KEY_FILE
```

The API refuses to start when the chosen provider's required variables are missing, and outside local development the pre-deploy step (`pnpm prisma:deploy`) refuses too, so a misconfigured deploy stops before it runs migrations. An unknown `STORAGE_PROVIDER` value stops it everywhere.

---

## Providers

| Provider   | Best for              | Key features                                                                           |
| ---------- | --------------------- | -------------------------------------------------------------------------------------- |
| Local      | Development           | Zero config, file system storage, signed links for private files                       |
| S3         | General production    | Private buckets, presigned download URLs, S3-compatible services via a custom endpoint |
| Cloudinary | Image-heavy apps      | Automatic optimization, on-the-fly transforms, built-in CDN                            |
| ImageKit   | Image-heavy apps      | Real-time optimization, smart cropping, CDN delivery                                   |
| GCS        | Google Cloud projects | Signed URLs, optional CDN base URL                                                     |

All providers implement the same `IStorageService` interface, so you can switch providers without changing application code.

The template ships all five so a new app can choose. Once your app has chosen, you can remove the providers it does not use, along with their SDK packages (`@aws-sdk/client-s3` and `@aws-sdk/s3-request-presigner`, `@google-cloud/storage`, `cloudinary`, `imagekit`), which otherwise only bring dependency alerts and updates. Count the rows each provider still holds first (`SELECT "provider", count(*) FROM "StoredFile" GROUP BY 1`) and keep any provider that still holds files you need, plus `local` for development.

---

## Architecture

```text
libs/api/integrations/src/lib/storage/
  interfaces/               # Shared interface for all providers
  providers/
    local-storage.service.ts
    s3-storage.service.ts
    cloudinary-storage.service.ts
    imagekit-storage.service.ts
    gcs-storage.service.ts
  file-types.ts             # Content-based type detection (file signatures)
  storage-path.ts           # Folder and file-name rules
  local-upload-signature.ts # Signed links for private local files
  local-uploads-static.ts   # The /uploads route for the local provider

libs/api/custom/src/lib/plugins/storage/
  storage.factory.ts        # Switches providers based on STORAGE_PROVIDER
  storage.service.ts        # Validation, database persistence, access checks
  storage.resolver.ts       # GraphQL mutations and queries
  stored-file.controller.ts # GET /api/files/:id for public files on a private bucket
```

The **storage factory** reads `STORAGE_PROVIDER` and returns the matching provider. The **storage service** checks each upload, handles file management and database persistence, and decides who may read a file. The **resolver** exposes everything via GraphQL. Provider configuration is validated at startup in `libs/api/config/src/lib/storage-config.ts`.

---

## What an upload may be, and where it lands

These rules hold for every provider and are enforced in `StorageService` before a provider is called.

**Type.** A file's type is decided from its content (its leading bytes), never from the file name or the MIME type the client sends. The stored extension and MIME type come from the detected type, and a file whose content is not allowed is refused with a 400.

- Avatars and organization logos: PNG, JPEG, GIF, WebP, or AVIF.
- The `uploadFile` mutation: the types listed in `STORAGE_ALLOWED_UPLOAD_TYPES`, a comma-separated list of `png`, `jpeg`, `gif`, `webp`, `avif`, `pdf`, `zip`, `docx`, `xlsx`, `pptx`, `mp3`, `wav`, `mp4`, `txt`, `csv`, `json`. Unset means images only. The API refuses to start on a name that is not in that list.
- SVG, HTML, and XML are not supported types. To accept another type, add its signature to `libs/api/integrations/src/lib/storage/file-types.ts`.

**Location.** The client never chooses where a file lands. `uploadFile(file, folder)` stores under `user_files/<the caller's user id>`; the optional `folder` only names a sub-folder below that (letters, digits, underscores, and hyphens, separated by `/`; `..`, leading slashes, and other characters are refused). The stored file name is rebuilt from a sanitized stem, a random suffix, and the detected extension; the original name is kept only as the `originalName` label.

---

## Public and private files

`StoredFile.isPublic` records whether a file was uploaded for anyone to see. Avatars and organization logos are public; everything sent through `uploadFile` is private.

**Public files** have a stable address in `url` and `publicUrl`, suitable for an `<img>`. Where the provider has permanent public URLs (a CDN, Cloudinary, ImageKit, GCS) it is the provider's. On a private S3 bucket it is the API's own route, `GET /api/files/<StoredFile id>`, which answers with a short-lived redirect to a presigned URL. That route needs no session, and an unknown id and a private file get the same 404. Because the stored address starts with the API's public origin, `API_URL` must be set to it; outside local development the API refuses to start on a private bucket without one.

**Private files** are read through the `getSignedUrl(uploadId, expiresIn)` query, available to the file's owner or a member of its organization. `expiresIn` is in seconds and is clamped to between 60 seconds and 24 hours (1 hour by default). A private file's `url` is not a way to open it.

---

## GraphQL API

### Mutations

```graphql
# Upload a file (stored under the caller's own folder; `folder` names a sub-folder)
uploadFile(file: Upload!, folder: String): UploadedFile!

# Upload the current user's avatar
uploadUserAvatar(file: Upload!): UploadedFile!

# Upload a logo for the active organization (requires membership)
uploadOrganizationLogo(file: Upload!): UploadedFile!

# Delete an uploaded file
deleteFile(uploadId: String!): Boolean!

# Remove the current user's avatar
removeUserAvatar: Boolean!

# Remove the active organization's logo (requires membership)
removeOrganizationLogo: Boolean!
```

The organization mutations act on the organization in the request's organization context (the `x-organization-id` header, or the user's active organization), not on an id passed as an argument.

### Queries

```graphql
# List files uploaded by the current user
userFiles(limit: Int, offset: Int): [UploadedFile!]!

# List files for an organization (members only)
organizationFiles(organizationId: String!, limit: Int, offset: Int): [UploadedFile!]!

# Get a short-lived signed URL for a private file
getSignedUrl(uploadId: String!, expiresIn: Int): String!
```

---

## Database schema

```prisma
enum StorageProvider {
  LOCAL
  S3
  CLOUDINARY
  IMAGEKIT
  GCS
}

model StoredFile {
  id             String          @id @default(uuid())
  createdAt      DateTime        @default(now())
  updatedAt      DateTime        @updatedAt
  provider       StorageProvider
  providerFileId String
  folder         String?
  filename       String
  originalName   String
  mimeType       String
  size           Int
  url            String
  publicUrl      String?
  isPublic       Boolean         @default(false)
  width          Int?
  height         Int?
  metadata       Json?
  userId         String?
  organizationId String?
  // relations to User and Organization (owner, avatar, logo) omitted

  @@index([userId])
  @@index([organizationId])
  @@index([provider, providerFileId])
}
```

`provider`, `providerFileId`, `url`, `publicUrl`, and `isPublic` are marked `/// @crudReadOnly`: they are written only by an upload, so the admin data browser shows them but cannot edit them (and cannot create a `StoredFile` from scratch).

---

## Environment variables reference

| Variable                       | Provider   | Description                                                                  |
| ------------------------------ | ---------- | ---------------------------------------------------------------------------- |
| `STORAGE_PROVIDER`             | All        | `local` (default), `s3`, `cloudinary`, `imagekit`, or `gcs`                  |
| `STORAGE_ALLOWED_UPLOAD_TYPES` | All        | Types `uploadFile` accepts (default: `png,jpeg,gif,webp,avif`)               |
| `LOCAL_STORAGE_PATH`           | Local      | Directory path (default: `./uploads`)                                        |
| `STORAGE_ALLOW_LOCAL`          | Local      | `true` allows `local` outside development (preview env or persistent volume) |
| `AWS_ACCESS_KEY_ID`            | S3         | Access key (required)                                                        |
| `AWS_SECRET_ACCESS_KEY`        | S3         | Secret key (required)                                                        |
| `AWS_S3_BUCKET`                | S3         | Bucket name (required)                                                       |
| `AWS_S3_REGION`                | S3         | Region (default: `us-east-1`)                                                |
| `AWS_S3_ENDPOINT`              | S3         | Endpoint for S3-compatible services (MinIO, R2, Spaces, Railway buckets)     |
| `AWS_S3_FORCE_PATH_STYLE`      | S3         | `true` only for path-style services such as MinIO                            |
| `AWS_S3_CDN_URL`               | S3         | Base URL for returned file URLs; when set, the bucket is treated as public   |
| `AWS_S3_PRIVATE`               | S3         | `true`/`false` overrides the private-bucket default                          |
| `CLOUDINARY_CLOUD_NAME`        | Cloudinary | Cloud name                                                                   |
| `CLOUDINARY_API_KEY`           | Cloudinary | API key                                                                      |
| `CLOUDINARY_API_SECRET`        | Cloudinary | API secret                                                                   |
| `IMAGEKIT_PUBLIC_KEY`          | ImageKit   | Public key                                                                   |
| `IMAGEKIT_PRIVATE_KEY`         | ImageKit   | Private key                                                                  |
| `IMAGEKIT_URL_ENDPOINT`        | ImageKit   | URL endpoint                                                                 |
| `GCS_PROJECT_ID`               | GCS        | Google Cloud project ID                                                      |
| `GCS_BUCKET`                   | GCS        | GCS bucket name                                                              |
| `GCS_KEY_FILE`                 | GCS        | Path to a service account key (or set `GOOGLE_APPLICATION_CREDENTIALS`)      |
| `GCS_CDN_URL`                  | GCS        | Optional CDN base URL                                                        |
| `API_URL`                      | S3 private | The API's public origin, used for `/api/files/<id>` addresses                |

---

## `local` is for development only

`local` writes files to the API container's own disk. On Railway (and any host that rebuilds the container on deploy) that disk is thrown away on every redeploy and restart, so every uploaded file is lost while the database still points at it.

Outside `NODE_ENV=development` and `test`, the API refuses to start when `STORAGE_PROVIDER` is unset or `local`, and `pnpm prisma:deploy` stops before it migrates. Set `STORAGE_ALLOW_LOCAL=true` only where losing uploads is acceptable (a preview environment) or where `LOCAL_STORAGE_PATH` is a persistent volume.

The `/uploads` route serves a file only when it is public or when the link was signed by `getSignedUrl` (an expiry plus a signature keyed with `JWT_SECRET`); anything else gets the same response as a missing file. Files are served with `X-Content-Type-Options: nosniff` and a sandboxing `Content-Security-Policy`; images are shown inline and every other type is a download. The route stays mounted after you switch to a cloud provider, so files stored locally before the switch remain readable.

---

## Provider-specific features

### S3

- The bucket is treated as **private** unless `AWS_S3_CDN_URL` is set (`AWS_S3_PRIVATE` overrides either way). On a private bucket the API sends no ACL, never stores the object's own URL, and serves avatars and logos through `/api/files/<id>`.
- `getSignedUrl` returns a presigned **download** URL.
- Compatible with S3-compatible services (MinIO, Cloudflare R2, DigitalOcean Spaces, Railway Storage Buckets) via `AWS_S3_ENDPOINT`. Railway buckets are private only, so leave `AWS_S3_CDN_URL` unset there and keep `AWS_S3_FORCE_PATH_STYLE=false`.

### Cloudinary

- Automatic image optimization and format conversion (JPEG, PNG, WebP, AVIF)
- On-the-fly transformations (resize, crop, format)
- Built-in CDN delivery

### ImageKit

- Real-time image optimization with smart cropping
- CDN delivery with URL-based transformations
- Built-in image analysis

### Google Cloud Storage

- Signed URL generation for private files
- Optional CDN base URL via `GCS_CDN_URL`
- Credentials from a key file or `GOOGLE_APPLICATION_CREDENTIALS`

---

## Frontend

The profile settings page uploads and removes the user's avatar, and the organization settings page uploads and removes the organization logo, both through the `AvatarUpload` component in `libs/web-ui/src/lib/components/avatar/` and the GraphQL mutations above.
