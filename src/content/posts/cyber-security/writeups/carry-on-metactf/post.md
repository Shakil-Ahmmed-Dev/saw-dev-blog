---
author: Shakil Ahmmed
pubDatetime: 2026-12-02T11:39:00+06:00
title: Carry On - MetaCTF Writeup
featured: false
draft: false
tags:
  - ctf
  - forensics
  - metactf
  - embedded-files
  - ctf-writeup
description: A MetaCTF Forensics challenge demonstrating how a file can be hidden inside other files.
coverImage:
  src: ./assets/img/thumb.png
  alt: Very Public Profiles - MetaCTF Writeup Thumbnail
---

## [Carry On](https://app.skillbit.com/challenges/33712)

**Platform:** MetaCTF/Skillbit

**Category:** Forensics

**Subcategory:** Embedded Files

## Statement

> Someone tried to walk something sensitive out of the facility last night on a USB stick. It held one file, a plan of the security screening hall, and nothing about that looked out of place. The drawing is genuine and opens exactly as it should, which is why it very nearly worked.<br />
> The file is heavier than the picture it shows. Work out what gave it away, and what they were carrying.<br /><br />
> [Challenge File](https://app.skillbit.com/api/v1/attachments/eyJhIjoiYXR0IiwiZXhwIjoxNzk2MjExNjc4LCJrIjoiY2Fycnktb24uemlwIiwidSI6OTM4NDh9e165476990f649bc3f9f87ade966d24e/carry-on.zip)

## Initial Understanding

This is clearly a case of Embedded Files, where one or more files can be hidden inside other files.

## Steps

- Unzipped the challenge file using `unzip carry-on.zip`.

![Zip Contents](./assets/img/challenge_zip_contents.png)

## Attempt 1

- Using exiftool on the image, hoping the result will have our flag.

![Exiftool Output](./assets/img/exiftool_output.png)

- It did not contain MetaCTF.

## Attempt 2 (What worked)

- Ran `binwalk checkpoint-plan.png`; found a zip file embedded inside the png.

![Binwalk Output](./assets/img/binwalk_output.png)

- Extracted the files using `binwalk -e checkpoint-plan.png`

![Binwalk Extract Output](./assets/img/binwalk_extract_output.png)

> [!TIP]
> The flag is inside `./_checkpoint-plan.png.extracted/note.txt`

![note.txt](./assets/img/note_txt.png)

<h3>That is our flag: <code>SkillBit{0n3_f1l3_c4n_c4rry_4n0th3r}</code></h3>
