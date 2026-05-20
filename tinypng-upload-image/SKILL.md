---
name: tinypng-upload-image
description: Compress an image with TinyPNG, upload the optimized file to the AnyWit admin image uploader, and return the final uploaded link. Use when the user gives you an image and asks for a compressed upload URL, a TinyPNG-to-backend upload flow, or a fresh image link to paste into code or content.
---

# TinyPNG Upload Image

## Overview

Use this skill for the repeatable flow: original image -> TinyPNG compression -> admin upload -> final URL.

## Workflow

1. Accept the source image path from the user.
2. Upload the original file to TinyPNG and download the optimized file.
3. Open `https://local-admin.anywit.com:5777/upload/image`.
4. Upload the optimized file.
5. Click `复制链接` on the newest uploaded item.
6. Read back the copied URL and verify it is the uploaded OSS link, not a temporary download link.

## Guardrails

- Prefer the newest uploaded item when multiple files are listed.
- Use the optimized file for the backend upload, not the original.
- If the user also asks to replace a code or content reference, use the returned URL as the replacement target.
- Return the final URL clearly and keep the answer short.
