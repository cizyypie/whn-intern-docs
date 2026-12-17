# Self-Hosted S3 Storage for SWB

**Role:** Backend Intern (fresh graduate) · **Period:** 30 Nov – Now · **Branch:** `feat/s3-storage` (16 commits)
**Tools:** Perl · MySQL · Docker · Garage (S3 storage)

---

## 1. Background & Problem

SWB is a web app written in Perl. When users upload photos (like ID cards or selfies), the app saves them on the **server's own disk** and keeps the file path in the database.

**My task:** find a free, self-hosted S3 storage (not AWS), try it on my laptop first, then connect it to SWB so **new uploads are saved in S3 storage instead of the server disk**.

```text
BEFORE
  User uploads photo ──► Saved on server disk ──► Database: file path

AFTER
  User uploads photo ──► Saved in Garage S3   ──► Database: file link
```

---

## 2. Research

**How SWB saves files today**
- Followed an upload from start to end: photo → saved on disk in a folder per hour → shown to users through the web server.
- About 120 places in the code use this upload logic.

**Choosing a storage tool**

| Tool | What I found | Decision |
|---|---|---|
| MinIO | Free version stopped getting updates (Feb 2026) | ❌ |
| SeaweedFS | Works, but more parts to set up | Backup option |
| **Garage** | Still updated, lightweight, made only for S3, private by default | ✅ Chosen |

**Trying it on my laptop**
- Ran Garage in Docker. Uploaded and downloaded files with a key; without the key, access was blocked.
- Wrote a small Perl script to upload and download a file, and confirmed the downloaded file was **exactly the same** as the original.

**Design**
- **First idea:** a bigger setup that could switch between disk and S3, plus extra routing in the web server.
- **Final idea (after mentor feedback):** keep changes small. One new upload function saves the file to Garage and stores the Garage link in the database. I removed the first idea.

```text
Study how SWB saves files
          │
          ▼
    Compare tools
          │
          ▼
    Test on laptop
          │
          ▼
     First design ──(mentor feedback)──► Simpler design
                                               │
                                               ▼
                                      Build and test in SWB
                                               │
                                               ▼
                                    Found: link cut off in DB
                                               │
                                               ▼
                                       Next: short link
```

---

## 3. What I Built

| Part | What it does |
|---|---|
| Local setup | Added Garage to the app's Docker setup, with settings in the config file and keys kept out of the code |
| Upload function | Saves a photo to Garage, detects the file type, and returns its link. Shows a clear error if something fails |
| Registration form | Contractor registration (ID card, selfie, permit photo) now saves photos to Garage |
| Read function | Gets a file from Garage using the app's key. Says "not found" or "storage down" clearly |
| File links | 3 existing file links in the app can now show photos stored in Garage |
| Cleanup | Shared the Garage connection code, so upload and read don't repeat it |

---

## 4. Testing

| Test | Result |
|---|---|
| Upload through the real registration form | ✅ Photos saved in Garage |
| Open a saved photo | ✅ Shows correctly |
| File missing / Garage turned off | ✅ Clear error message |
| Old photos on disk | ✅ Still work |

---

## 5. Problems Found

- **Link cut off in the database:** the ID card link is 76 characters, but one column only holds 64. It was cut **without any error**. This is why I'm now building short links.
- **Wrong "success" message:** some file links answered "OK" but sent an error text instead of the photo. Fixed for Garage files.
- **A timeout not caused by my change:** registration timed out because the email server isn't reachable in the dev setup. Found by reading the logs.

---

## 6. Status & Next Steps

**In progress: short links**
Save a short link (~40 characters) in the database instead of the long Garage link. When someone opens it, the app checks a signed token (JWT) and shows the photo from Garage.

```text
SAVE
  Upload photo ──► Save in Garage ──► Make short ID + signed token ──► Database: short link

OPEN
  Open short link ──► Token valid? ──no──► Error
                           │
                          yes
                           ▼
                Show photo from Garage
```

| Step | Status |
|---|---|
| Design + mentor approval | ✅ Done |
| New database table | ✅ Done |
| Settings + secret key | ⏳ In progress |
| Short-link code + connect to registration | ⬜ Next |
| Full test | ⬜ Next |

**Later:** move the other uploads (more photos, PDFs, videos) to Garage, and set up Garage for production.
