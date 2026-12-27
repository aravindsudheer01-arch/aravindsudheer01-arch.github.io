---
slug: wedding-roll
title: Wedding Roll, a disposable camera in the browser.
summary: A Malay-first camera and shared photobook for two wedding celebrations with over 300 guests. Guests could keep taking pictures while earlier shots uploaded over mobile data.
category: software
kind: Live event application
period: "December 2026"
reviewed: "2026-12-27"
role: Product design, full-stack development, AWS hosting and load testing
tools: [Next.js, TypeScript, PostgreSQL, AWS EC2, Amazon S3, Nginx]
order: 25
featured: false
image: assets/images/wedding-roll.webp
image_alt: Three phone screenshots showing the English camera prompt, the live camera with Malay controls and the shared photobook with guest photos.
image_caption: From left to right, the English camera prompt in dark mode, the live viewfinder in Malay and the photobook with Most liked selected.
repository: https://github.com/aravindsudheer01-arch/wedding-roll-portfolio
sources:
- label: Application source and local setup
  url: https://github.com/aravindsudheer01-arch/wedding-roll-portfolio
- label: AWS sizing decision and load-test findings
  url: https://github.com/aravindsudheer01-arch/wedding-roll-portfolio#what-the-load-test-showed
---

## The brief

I built Wedding Roll for a friend’s wedding events on 12 and 19 December 2026, with more than 300 guests across the two dates. Both events ran with no reported issues.

## Designing for the guests

One celebration took place in a smaller town, with older relatives among the guests. I wanted someone who scanned the QR code at their table to recognise what to do next. The camera opened in Malay, so guests could get started in a familiar language. They entered a display name, enabled the camera and tapped one large shutter button. The stack of photos beside it opened the shared album. Instructions were a tap away, and guests could switch to English in settings.

View the [English camera prompt](../../assets/images/wedding-roll-enable-camera.webp), [Malay viewfinder](../../assets/images/wedding-roll-viewfinder.webp) or [shared photobook](../../assets/images/wedding-roll-photobook.webp) at full size.

## Choosing an AWS server

I started with the traffic pattern. Browsing thumbnails was light work, but a group of guests pressing the shutter together could produce dozens of large files at once. I used an existing Sydney EC2 t3.small with 2 GiB of memory to run Next.js and PostgreSQL behind Nginx. For a short event, one server kept the deployment and database simple. Burstable CPU suited intermittent traffic, but sustained image processing was the sizing risk.

I kept the originals in a private S3 bucket in Sydney. A phone uploaded directly with a short-lived signed form. The server validated the upload, generated smaller gallery copies and recorded the shot in PostgreSQL. This kept large uploads off the web server’s inbound connection and let organisers download the originals later.

## What happened on unreliable connections

The camera saved each shot on the phone before starting its upload. A guest could take the next picture while the queue retried on mobile data. Each shot kept the same upload ID across retries. The server recorded the photo and deducted one shot in a single database transaction, so a retry could finish a pending upload without counting it twice.

## Admin dashboard

I built a password-protected dashboard so organisers could track uploads during the event. They could see how many photos had arrived in the past hour, search by guest name and choose which photos to show in the shared album. After the event, they could select winners and download either the winning shots or the full collection.

[![Wedding Roll admin dashboard with upload totals, guest rolls, photo moderation filters and ZIP downloads.](../../assets/images/wedding-roll-admin.webp)](../../assets/images/wedding-roll-admin.webp)

This snapshot shows **227 uploads**, **96 published photos** and **68 guest rolls**. Each roll represents one browser session. [View the dashboard at full size](../../assets/images/wedding-roll-admin.webp).

## Limitations under sustained uploads

In a separate stress test, 400 simulated guests each submitted 25 photos to an album that already had 10,000 entries. All 10,000 new photos appeared once. The last arrived after 100 minutes and 15 seconds. CPU averaged 99.5% during the first 71 minutes, and backlogged uploads needed retries. The simulator shared the host and required two handoffs, so the timings include test overhead.

The live events showed the value of starting small. If a future event needed thousands of simultaneous uploads to appear within minutes, I would move image processing to a worker and repeat the test with a separate load generator before choosing a larger server.

## What I would build next

I’ve already adapted the camera for an anniversary with a separate album, print design and language options. I would turn that code-based configuration into an organiser workflow for choosing the event date, language, frame and competition settings, previewing a sample print and generating a QR code.
